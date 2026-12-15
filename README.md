# Open Client Protocol (OCP)

An open, extensible protocol for communication between Minecraft servers, clients, and mods.

OCP provides a small set of standard messages for notifications, session presence, advisory server policies, and arbitrary application data. It is independent of any particular client, mod loader, server implementation, or programming language.

OCP is a specification, not a library. Implementations may use any internal architecture. It is not an anticheat, permission system, or mechanism for remotely controlling client functionality.

**Specification version:** 1 (draft)

## 1. Protocol overview

OCP communicates over an existing Minecraft connection using a mutually supported transport binding. The transport must provide reliable, ordered, discrete message boundaries. The Minecraft transport bindings are defined in [Section 5](#5-transport-bindings).

Each transport message contains exactly one OCP message:

```
[message_id: VarUInt][payload: message-specific bytes]
```

There are no mandatory request identifiers, timestamps, checksums, heartbeat messages, or repeated protocol versions. The underlying transport handles framing and delivery.

| ID | Identifier | Direction | Purpose |
| --- | --- | --- | --- |
| `0x00` | `ocp:hello` | Bidirectional | Protocol negotiation |
| `0x01` | `ocp:notification` | Server → Client | Display a notification |
| `0x02` | `ocp:presence` | Server → Client | Describe the current session |
| `0x03` | `ocp:policy` | Server → Client | Advertise advisory restrictions |
| `0x04` | `ocp:data` | Bidirectional | Transfer arbitrary application data |

The JSON examples below describe the decoded contents of messages. **OCP uses binary encoding on the wire**, not JSON. The JSON `type` field corresponds to the numeric message ID and is not transmitted as a string.

In this specification, MUST and MUST NOT denote requirements, SHOULD denotes a recommendation, and MAY denotes an optional behavior.

## 2. Binary encoding

| Type | Encoding |
| --- | --- |
| `UInt8` | One unsigned byte |
| `VarUInt` | Unsigned LEB128, representing an integer from 0 through 2³² − 1 |
| `String` | Byte length as `VarUInt`, followed by that many UTF-8 bytes |
| `Identifier` | A `String` satisfying the identifier rules below |
| `Bytes` | All remaining bytes in the message |

VarUInt values MUST use their shortest representation. Encodings longer than five bytes, overflowing values, and invalid UTF-8 strings MUST be rejected. String lengths count bytes, not characters.

Identifiers use the following syntax:

```
namespace:name
```

They are case-sensitive, consist only of lowercase ASCII letters, digits, underscores, periods, hyphens and (in the name) forward slashes, and MUST match:

```regex
^[a-z0-9][a-z0-9_.-]*:[a-z0-9][a-z0-9_./-]*$
```

An identifier MUST NOT exceed 128 bytes. The `ocp` namespace is reserved for identifiers defined by the OCP specification. Other namespaces are independently managed by their respective developers; OCP does not require a centralized registration service.

A complete OCP message MUST NOT exceed 65,536 bytes, including its message ID. A transport binding MAY impose a smaller limit. Version 1 does not define fragmentation or compression.

## 3. Messages

### 3.1. `ocp:hello` (`0x00`)

Establishes OCP support and negotiates a mutually supported protocol version. The server initiates the handshake after the Minecraft connection is ready for the selected transport binding.

**Server → Client**

```json
{
  "type": "ocp:hello",
  "payload": {
    "versions": [1]
  }
}
```

The payload is a nonempty sequence of `VarUInt` version numbers, with no count prefix. Versions MUST be positive, unique, and in ascending order. The sequence MUST contain at most 16 entries.

**Client → Server**

```json
{
  "type": "ocp:hello",
  "payload": {
    "version": 1
  }
}
```

The response contains exactly one `VarUInt`, selecting the highest mutually supported version. If none is supported, the client MUST NOT respond.

A successful version 1 exchange is `00 01` in each direction, excluding Minecraft transport framing.

The client MAY begin exchanging OCP messages after sending its response. The server MUST verify that the selected version was offered before accepting or sending further OCP messages. Other messages received before negotiation completes MUST be ignored.

If no valid response arrives, OCP remains inactive and ordinary Minecraft communication continues. A transport binding MUST provide a means of initiating negotiation safely with peers that do not support OCP. The server MUST NOT assume support simply because the Minecraft connection succeeded.

The handshake is performed once per logical server session. Further hello messages after successful negotiation are ignored. The encoding of `ocp:hello` remains stable across protocol versions. No client name, mod inventory, hardware information or credentials are exchanged.

### 3.2. `ocp:notification` (`0x01`)

Requests that the client present a notification to the player. Appearance, placement, sound, dismissal, and display preferences are controlled by the receiving client.

```json
{
  "type": "ocp:notification",
  "payload": {
    "severity": "info",
    "duration_ms": 5000,
    "title": "Party invitation",
    "message": "Your party is ready!"
  }
}
```

Payload fields, in wire order:

| Field | Type | Description |
| --- | --- | --- |
| `severity` | `UInt8` | Notification category |
| `duration_ms` | `VarUInt` | Suggested display duration in milliseconds; 0 uses the client default |
| `title` | `String` | Title, at most 256 bytes |
| `message` | `String` | Message, at most 4,096 bytes |

Severity values:

| Value | Name |
| --- | --- |
| `0` | `default` |
| `1` | `info` |
| `2` | `success` |
| `3` | `warning` |
| `4` | `error` |

Unknown severity values MUST be treated as `default`. The title or message MAY be empty, but not both. Text is plain Unicode text, not executable markup. Clients MAY clamp the duration, suppress notifications, or apply rate limits. Notifications MUST NOT be interpreted as commands or require a response.

### 3.3. `ocp:presence` (`0x02`)

Describes the player's current activity within the connected server. Presence may be used by client interfaces, social integrations, replay systems, or mods.

```json
{
  "type": "ocp:presence",
  "payload": {
    "activity": "BedWars",
    "details": "Doubles",
    "state": "In progress",
    "party_size": 2,
    "party_capacity": 2
  }
}
```

The payload begins with a `UInt8` field mask. Only fields indicated by the mask are present, encoded in ascending bit order.

| Bit | Field | Type | Description |
| --- | --- | --- | --- |
| 0 | `activity` | `String` | Current activity or game mode |
| 1 | `details` | `String` | Additional activity information |
| 2 | `state` | `String` | Current activity state |
| 3 | `party_size`, `party_capacity` | Two `VarUInt` values | Current party size, then maximum capacity |

Each presence string MUST NOT exceed 256 bytes. Party size MUST NOT exceed party capacity; capacity MUST be greater than zero. Bits 4–7 are reserved and MUST be zero in version 1.

Each message replaces the entire previous presence snapshot. Omitted fields are cleared, not preserved. An empty snapshot (`02 00`) clears all presence information. Presence is also cleared when the logical server session ends.

OCP does not transmit presence to external services. Any external sharing is a separate client feature subject to the player's preferences.

### 3.4. `ocp:policy` (`0x03`)

Advertises the server's requested restrictions to clients and mods. Policies are declarative and advisory. OCP does not disable mods, revoke permissions, require capability declarations, or prescribe enforcement.

```json
{
  "type": "ocp:policy",
  "payload": {
    "restrictions": [
      "ocp:freecam",
      "ocp:entity_radar",
      "ocp:fullbright"
    ]
  }
}
```

Payload fields, in wire order:

| Field | Type | Description |
| --- | --- | --- |
| Restriction count | `VarUInt` | Number of identifiers, at most 256 |
| `restrictions` | Sequence of `Identifier` | Requested restrictions |

The list MUST contain unique identifiers. Every policy message replaces the previous policy in its entirety. An empty list (`03 00`) clears all restrictions. Policies expire when the logical server session ends.

The following identifiers have standardized advisory meanings:

| Identifier | Requested behavior |
| --- | --- |
| `ocp:all_mods` | Refrain from using optional mods |
| `ocp:fullbright` | Refrain from artificially increasing world lighting beyond ordinary gameplay settings |
| `ocp:freecam` | Refrain from using an independently controlled camera outside ordinary gameplay |
| `ocp:entity_radar` | Refrain from displaying radar information derived from entity positions |
| `ocp:automatic_clicking` | Refrain from automatically generating clicks |

Third parties MAY define additional restriction identifiers in their own namespaces. Receivers SHOULD preserve unknown identifiers and make them available to interested extensions. Unknown restrictions do not invalidate the policy. Omission of a restriction does not imply that an activity is permitted under all server rules.

Implementations supporting policy handling SHOULD expose the current snapshot and changes to interested mods or extensions. It is entirely up to those implementations to decide whether and how to act on it. No acknowledgment or proof of enforcement is required. Servers MUST NOT treat OCP support as proof that a client complies with a policy.

### 3.5. `ocp:data` (`0x04`)

Transfers arbitrary data between clients and servers. It allows independent extensions to define their own formats and semantics without adding new OCP message types or modifying this specification.

```json
{
  "type": "ocp:data",
  "payload": {
    "identifier": "navigation:waypoints",
    "data": {
      "waypoints": [
        {
          "id": "spawn",
          "position": [120, 64, -230],
          "label": "Spawn"
        }
      ]
    }
  }
}
```

This example illustrates an application that chooses JSON for its data. It does not define a waypoint format or reserve the `navigation` namespace. The `data` object would be serialized by that application into UTF-8 JSON bytes before being transmitted.

Payload fields, in wire order:

| Field | Type | Description |
| --- | --- | --- |
| `identifier` | `Identifier` | Application-defined data identifier |
| `data` | `Bytes` | Opaque application payload, possibly empty |

The payload may contain JSON, binary structures, text, or any other format agreed upon by the application. There is no mandatory schema, format indicator, length prefix for `data`, or channel registration. Its length is determined by the transport message boundary.

Examples of independently defined identifiers include `navigation:waypoints`, `quests:progress`, `example:match_status`, and `replay:markers`. None is assigned or interpreted by the OCP core.

Receivers dispatch data by identifier to interested handlers. If no handler exists, the receiver SHOULD discard the data without decoding or copying its contents unnecessarily. The same format is used in both directions. An extension may define its own versioning, request identifiers, responses, and negotiation within its application payload.

OCP does not grant access to files, credentials, executable code, or other client resources. Such behavior is outside the protocol and remains under the control of the receiving implementation.

## 4. Compatibility and lifecycle

- Unknown message IDs MUST be ignored using the enclosing transport message boundary.
- Malformed messages MUST NOT be dispatched or partially applied. Known messages MUST consume the entire payload, except that `ocp:data` explicitly consumes the remaining bytes as opaque data.
- Invalid messages MUST NOT corrupt existing presence or policy state. Implementations MAY log, rate-limit, or otherwise handle abusive traffic according to their own security policies.
- Both peers MUST use the negotiated protocol version. Incompatible changes to the format or semantics of existing messages require a new version.
- On disconnect or transfer to another logical server, negotiation, presence, policy, and application-specific session state MUST be reset. Persistent player settings remain unchanged by OCP itself.
- An implementation MAY choose not to render notifications, use presence, or act on policies. It MUST still handle the core message framing safely.

New applications SHOULD use `ocp:data` rather than request additional core message IDs. Core additions should be reserved for functionality that genuinely belongs to the protocol itself.

## 5. Transport bindings

All bindings carry one complete OCP binary message, including its numeric message ID, over the existing Minecraft connection. No Base64, JSON, or additional OCP framing is used. The examples below send a version 1 hello (`00 01`) in either direction. Hexadecimal examples show packet fields only, excluding the Minecraft packet ID and outer framing.

### 5.1. Bedrock Edition

Use [`ScriptMessagePacket`](https://mojang.github.io/bedrock-protocol-docs/1.26.51/packets/script-message-packet/) (`0xB1`, decimal 177) with the following fields:

| Field | Minecraft type | OCP value |
| --- | --- | --- |
| `MessageId` | String | `ocp:main` |
| `MessageValue` | String | Raw OCP message bytes |

Both fields are documented as strings. On the wire, each is prefixed by its byte length as a VarUInt. For OCP, `MessageValue` MUST be handled as opaque bytes, not as UTF-8 text.

```text
ScriptMessagePacket {
    MessageId: "ocp:main"
    MessageValue: "\x00\x01"
}
```

The escaped value represents two actual bytes, not the literal characters `\x00\x01`. For example, a C++ packet implementation with byte-preserving `std::string` fields could use:

```cpp
packet.messageId = "ocp:main";
packet.messageValue = std::string("\x00\x01", 2);
```

The resulting packet fields are:

```hex
08 6F 63 70 3A 6D 61 69 6E 02 00 01
```

Some libraries, such as [gophertunnel](https://github.com/Sandertv/gophertunnel/blob/master/minecraft/protocol/packet/script_message.go), expose the value as a byte array and serialize it with a VarUInt length, matching the [string wire layout](https://github.com/Sandertv/gophertunnel/blob/master/minecraft/protocol/writer.go). Others, such as [CloudburstMC](https://github.com/CloudburstMC/Protocol/blob/3.0/bedrock-codec/src/main/java/org/cloudburstmc/protocol/bedrock/codec/v486/serializer/ScriptMessageSerializer_v486.java), use text string codecs. Arbitrary OCP bytes may contain invalid UTF-8 or embedded nulls. Text conversion, validation, replacement characters, or null termination can therefore corrupt the message.

Implementations MUST use byte-preserving handling for `ocp:main` at every relevant endpoint and proxy. A text-only API that cannot preserve arbitrary bytes is not sufficient for this binding; do not silently substitute Base64 or another encoding. This binding does not imply that the public Bedrock scripting API or `/scriptevent` exposes the required packet access.

### 5.2. Java Edition (1.13 and later)

Use the play-state Plugin Message (`custom_payload`) packet in either direction. Its channel is a namespaced Minecraft identifier, followed by the raw payload occupying the remaining packet bytes.

```text
CustomPayload {
    Channel: "ocp:main"
    Data: [0x00, 0x01]
}
```

```hex
08 6F 63 70 3A 6D 61 69 6E 00 01
```

Unlike Bedrock, the payload is binary by design and has no separate data length prefix. Modern Java modding APIs may require a registered custom payload codec in both directions; that codec MUST write the OCP bytes directly, without an inner length prefix.

Register `ocp:main` through the platform's supported channel registration mechanism before sending the server hello. For example, with Bukkit-compatible plugin messaging, the client advertises the channel using:

```text
CustomPayload {
    Channel: "minecraft:register"
    Data: [0x6F, 0x63, 0x70, 0x3A, 0x6D, 0x61, 0x69, 0x6E]
}
```

The registration payload is the UTF-8 text `ocp:main` as raw bytes, without an inner string length or trailing null. Multiple channel names, if present, are separated by null bytes. Registration is not an OCP hello; the server still initiates the OCP handshake after registration. Platforms using other registration mechanisms may use their native equivalents.

See [Java packet formats](https://minecraft.wiki/w/Java_Edition_protocol/Packets), [plugin channels](https://minecraft.wiki/w/Java_Edition_protocol/Plugin_channels), [Paper plugin messaging](https://docs.papermc.io/paper/dev/plugin-messaging/), and [Fabric networking](https://docs.fabricmc.net/develop/networking).

### 5.3. Java Edition (before 1.13)

Use the legacy play-state Plugin Message packet in either direction, with the case-sensitive channel `OCP` instead of `ocp:main`.

```text
PluginMessage {
    Channel: "OCP"
    Data: [0x00, 0x01]
}
```

For Java 1.8 through 1.12.2, the packet fields are:

```hex
03 4F 43 50 00 01
```

These versions use a length-prefixed channel string followed by the remaining raw payload. Older versions may have a native payload length field: Java 1.7.x, for example, uses a two-byte big-endian length, so the same fields are `03 4F 43 50 00 02 00 01`. Retain the native framing of the target version; do not add an extra OCP length field.

Where channel registration is required, advertise `OCP` using the legacy `REGISTER` channel:

```text
PluginMessage {
    Channel: "REGISTER"
    Data: [0x4F, 0x43, 0x50]
}
```

See the versioned packet definitions for [1.7](https://github.com/PrismarineJS/minecraft-data/blob/master/data/pc/1.7/proto.yml), [1.8](https://github.com/PrismarineJS/minecraft-data/blob/master/data/pc/1.8/proto.yml), and [1.12.2](https://github.com/PrismarineJS/minecraft-data/blob/master/data/pc/1.12.2/proto.yml).

### 5.4. Transport requirements

Filter incoming messages by the exact transport channel or identifier before OCP decoding. Use the packet ID, connection state, framing, compression and encryption of the target Minecraft version. The effective OCP message limit is the smaller of the OCP limit and the limits of the transport and platform; modern Java servers commonly limit unknown serverbound custom payloads to 32,767 bytes, for example.

These are draft bindings. Packet layouts and registration conventions are documented, but implementations MUST verify safe negotiation with unsupported peers and end-to-end byte preservation on their target versions before deployment. In particular, a successful hello alone does not demonstrate that a Bedrock codec preserves arbitrary binary data. Test the `ocp:data` vector containing `00 FF` in Section 6 as well.

## 6. Implementation examples

The following hexadecimal vectors include the OCP message ID but exclude the underlying transport framing. Spaces are for readability.

| Message | Bytes |
| --- | --- |
| Server hello, version 1 | `00 01` |
| Client hello, version 1 | `00 01` |
| Clear presence | `02 00` |
| Clear policy | `03 00` |
| Data, `example:test`, bytes `00 FF` | `04 0C 65 78 61 6D 70 6C 65 3A 74 65 73 74 00 FF` |

A notification with severity `info`, duration 5000 ms, title `Hive`, and message `Party ready` occupies 21 bytes:

```hex
01 01 88 27 04 48 69 76 65 0B 50 61 72 74 79 20 72 65 61 64 79
```

Implementations can decode the message ID once and dispatch directly to the corresponding handler. No polling, additional connections, or recurring OCP traffic is necessary. Application payloads can be passed as borrowed byte views when their lifetimes allow it.

## License

The Open Client Protocol specification is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Independent implementations may use their own licenses.
