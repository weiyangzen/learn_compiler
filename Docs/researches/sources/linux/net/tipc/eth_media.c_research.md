# Research: sources/linux/net/tipc/eth_media.c

## Purpose
`eth_media.c` registers Ethernet as a TIPC layer-2 bearer media type. It provides address string formatting and conversions between raw Ethernet MAC addresses, TIPC media addresses, and discovery-message media-address payloads.

## Important APIs/data structures
- `tipc_eth_addr2str()` formats a `struct tipc_media_addr` as a MAC string using `%pM`.
- `tipc_eth_addr2msg()` writes media type and MAC bytes into the fixed discovery media info area.
- `tipc_eth_raw2addr()` converts a raw MAC into `struct tipc_media_addr`, sets `media_id`, and marks broadcast addresses.
- `tipc_eth_msg2addr()` skips the discovery preamble and calls the raw converter.
- `eth_media_info` is the exported `struct tipc_media` descriptor for `"eth"`.

## Control flow
TIPC bearer registration uses `eth_media_info`. When discovery or management needs text, `addr2str()` validates buffer size and formats the MAC. When building discovery messages, `addr2msg()` fills the media info area. When receiving discovery or raw layer-2 input, `msg2addr()` or `raw2addr()` normalize addresses into `struct tipc_media_addr`. Actual send/enable/disable operations are delegated to shared layer-2 helpers.

## Dependencies
The file depends on `core.h` and `bearer.h`, plus Ethernet helpers and constants such as `ETH_ALEN`, `ether_addr_copy()`, and `is_broadcast_ether_addr()`. It uses shared TIPC layer-2 callbacks `tipc_l2_send_msg()`, `tipc_enable_l2_media()`, and `tipc_disable_l2_media()`.

## Integration points
- Discovery uses `addr2msg()` and `msg2addr()` through the media callback table.
- Bearer setup uses media defaults for priority, tolerance, min/max link windows, hardware address length, and type ID.
- Layer-2 send/enable/disable code is shared with other L2 media implementations.

## Risks
- `addr2str()` requires an 18-byte buffer; callers must honor return value.
- Discovery media info for Ethernet includes a type byte/preamble before the MAC, unlike InfiniBand in this subset, so `msg2addr()` must skip the right offset.
- Broadcast detection determines whether discovery messages are dropped as corrupt; incorrect detection affects link setup.

## Test/build signals
- Build with Ethernet bearer support and verify `eth_media_info` links against common L2 helpers.
- Discovery tests should validate MAC serialization/deserialization, broadcast MAC marking, and formatted address output for too-small and sufficient buffers.
