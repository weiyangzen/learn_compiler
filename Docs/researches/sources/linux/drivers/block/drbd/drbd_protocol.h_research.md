# Research: sources/linux/drivers/block/drbd/drbd_protocol.h

## Purpose

This header is the wire-protocol contract for DRBD replication traffic. It defines packet opcodes, packet header layouts, feature flags, and payload structures used across the data socket and meta socket. The file is protocol-critical: changing field layouts or constants here changes what peers send, receive, and negotiate on the network.

## Important APIs/Data Structures

- `enum drbd_packet`: the master opcode list for DRBD network messages. It separates data-plane operations such as `P_DATA`, `P_TRIM`, `P_ZEROES`, and `P_RS_THIN_REQ` from control/metadata operations such as `P_PROTOCOL`, `P_UUIDS`, `P_STATE`, and `P_CONNECTION_FEATURES`.
- Packet headers:
  - `struct p_header80`
  - `struct p_header95`
  - `struct p_header100`
  These encode protocol-era-specific framing, including the addition of `volume` in `p_header100`.
- Data request/ack payloads:
  - `struct p_data`
  - `struct p_trim`
  - `struct p_wsame`
  - `struct p_block_ack`
  - `struct p_block_req`
- Handshake and negotiation payloads:
  - `struct p_connection_features`
  - `struct p_protocol`
  - `struct p_sizes`
  - `struct p_rs_param`, `p_rs_param_89`, `p_rs_param_95`
- State and metadata payloads:
  - `struct p_state`
  - `struct p_req_state`
  - `struct p_req_state_reply`
  - `struct p_uuids`
  - `struct p_rs_uuid`
- Capability/behavior flags:
  - data-plane flags `DP_*` such as `DP_FLUSH`, `DP_DISCARD`, `DP_SEND_WRITE_ACK`, `DP_ZEROES`
  - feature flags `DRBD_FF_TRIM`, `DRBD_FF_THIN_RESYNC`, `DRBD_FF_WSAME`, `DRBD_FF_WZEROES`
- Compression/bitmap definitions:
  - `enum drbd_bitmap_code`
  - `struct p_compressed_bm`

## Control Flow

The file does not execute code, but it defines the control vocabulary that runtime code follows:

- A sender chooses a `drbd_packet` opcode and serializes one of the matching packed structs behind an appropriate header.
- Connection setup negotiates supported protocol versions and optional features with `P_CONNECTION_FEATURES`, `P_PROTOCOL`, and versioned resync parameter structs.
- Data replication and resync requests travel through `p_data`, `p_trim`, `p_wsame`, `p_block_req`, and related ack/reply structures.
- State synchronization uses `p_state`, `p_req_state`, and `p_req_state_reply`.
- Feature-dependent behavior is encoded in flags rather than separate packet families. For example, discard/zero semantics are distinguished by `DP_DISCARD`, `DP_ZEROES`, and the negotiated `DRBD_FF_WZEROES` capability.

## Dependencies

- Kernel integer typedefs such as `u8`, `u16`, `u32`, and `u64`.
- Protocol-wide constants coming from included DRBD headers, especially `SHARED_SECRET_MAX`, `UI_EXTENDED_SIZE`, `BM_*`, and related metadata sizing constants visible in field declarations and comments.
- Compiler packing support through `__attribute__((packed))`, guarded by the local `__packed` fallback.

## Integration Points

- Any DRBD sender/receiver path that serializes or parses packets depends on these exact definitions.
- Generic-netlink admin paths indirectly depend on this header when they update negotiated network parameters, because they eventually trigger packets like `P_PROTOCOL_UPDATE` or size/sync parameter exchanges.
- Storage feature propagation is integrated through `struct o_qlim` and `struct p_sizes`, which carry queue-limit and discard/write-same capabilities across the connection.
- Backward compatibility is explicit: multiple header versions and multiple resync parameter layouts show that runtime code must branch on protocol version when choosing how to encode/decode messages.

## Risks

- This file is ABI-sensitive. Any field reorder, size change, or constant renumbering can break peer interoperability.
- Several comments explicitly warn that new defines require a protocol version bump or new feature flags. Ignoring that rule would create silent misinterpretation between peers.
- The protocol mixes semantic evolution into flags and versioned structs, so senders/receivers must gate behavior carefully or older peers may accept messages they cannot interpret correctly.
- Packed structs plus network byte order create alignment and endian sensitivity. Callers must serialize exactly as documented.
- The `block_id` and barrier comments note special fields that are echoed rather than interpreted by the peer, which is easy to misuse if code starts treating them as portable identifiers.

## Test/Build Signals

- Build signal: extensive use of `__packed` and fixed-width types shows the compiler must preserve exact byte layouts.
- Compatibility signal: comments repeatedly state "must not be changed without changing the protocol version," which acts as the primary maintenance contract.
- Capacity signal: `DRBD_SOCKET_BUFFER_SIZE 4096` documents a transport/build assumption that bitmap packets fit in one page-sized buffer on both ends.
- There are no direct tests in the header; validation would come from successful peer negotiation, packet parsing, and cross-version interoperability in higher-level DRBD networking code.
