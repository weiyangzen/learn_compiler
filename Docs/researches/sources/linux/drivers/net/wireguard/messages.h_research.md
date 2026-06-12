# Research: sources/linux/drivers/net/wireguard/messages.h

## Purpose
This header defines WireGuard on-wire message sizes, limits, packet structures, alignment requirements, and packet headroom constants.

## Important APIs/Data Structures
- `enum noise_lengths`, `noise_encrypted_len()`, and message structs define the cryptographic message layout.
- `struct message_header`, `message_macs`, `message_handshake_initiation`, `message_handshake_response`, `message_handshake_cookie`, and `message_data` model the protocol packets.
- `enum limits` defines rekey, reject, keepalive, queue, staged-packet, and handshake-rate constants.
- `DATA_PACKET_HEAD_ROOM`, `SKB_HEADER_LEN`, and `MESSAGE_PADDING_MULTIPLE` drive SKB allocation and MTU behavior.

## Control Flow
There is no runtime flow. The constants and packed-style structs are consumed by send, receive, socket, noise, queueing, and device code to serialize/parse packets and size buffers.

## Dependencies
It depends on Curve25519, ChaCha20-Poly1305, BLAKE2s, Linux parameter/kernel helpers, and SKB definitions.

## Integration Points
- Noise handshake code uses the handshake structs and cryptographic sizes.
- Send/receive code use `MESSAGE_*` types and `message_data_len()` for validation and encapsulation.
- Device setup uses headroom/tailroom and minimum message length for MTU calculations.

## Risks
- These definitions are protocol ABI; changing sizes or field order breaks interoperability.
- Limit constants affect security and performance, including replay windows, rekey timing, rate limiting, and queue bounds.
- `message_header` relies on little-endian encoding to represent type plus zero reserved bytes efficiently.

## Test/Build Signals
- Compile-time users catch many size/name changes.
- Interoperability, packet parsing, rekey, replay, and MTU tests are the meaningful behavioral signals.
