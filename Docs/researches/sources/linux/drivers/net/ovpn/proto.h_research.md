# Research: sources/linux/drivers/net/ovpn/proto.h

## Purpose
This header defines OpenVPN data-channel wire constants for AEAD nonces and DATA_V2 opcodes, plus inline helpers for parsing and composing the 32-bit opcode/key-id/peer-id word.

## Important APIs/Data Structures
- Nonce constants: `OVPN_NONCE_SIZE`, `OVPN_NONCE_TAIL_SIZE`, and `OVPN_NONCE_WIRE_SIZE`.
- Opcode masks: `OVPN_OPCODE_KEYID_MASK`, `OVPN_OPCODE_PKTTYPE_MASK`, and `OVPN_OPCODE_PEERID_MASK`.
- Packet types: `OVPN_DATA_V1`, `OVPN_DATA_V2`, and `OVPN_PEER_ID_UNDEF`.
- Helpers: `ovpn_opcode_from_skb()`, `ovpn_peer_id_from_skb()`, `ovpn_key_id_from_skb()`, and `ovpn_opcode_compose()`.

## Control Flow
The helpers read a big-endian 32-bit word from skb data, extract bitfields with `FIELD_GET()`, or compose a host-order word with `FIELD_PREP()`. They assume the caller has already pulled enough skb head data.

## Dependencies
It depends on Linux bitfield and skb APIs and local main definitions. It is intentionally low-level and does not validate skb length itself.

## Integration Points
UDP receive parses the opcode and peer id after the UDP header. TCP receive parses opcode after strparser packet extraction. Crypto send paths can compose the DATA_V2 header using opcode, key id, and peer id.

## Risks
Incorrect skb pull discipline before calling these helpers can read beyond linear data. Endianness is split between parsing big-endian wire values and returning host-order fields; callers composing wire headers must serialize appropriately.

## Test/Build Signals
Unit-style checks should verify field extraction/composition for DATA_V2, key ids, peer ids, and `OVPN_PEER_ID_UNDEF`. Integration signals are correct UDP/TCP classification of DATA_V2 versus control or unsupported DATA_V1 packets.
