# Research: sources/linux/net/tipc/ib_media.c

## Purpose
`ib_media.c` registers InfiniBand as a TIPC layer-2 bearer media type. It mirrors the Ethernet media adapter pattern while using InfiniBand hardware address length, formatting, broadcast comparison, and a media-specific maximum link window.

## Important APIs/data structures
- `TIPC_MAX_IB_LINK_WIN` caps InfiniBand bearer max window at `500`.
- `tipc_ib_addr2str()` formats a 20-byte InfiniBand address with `%20phC`.
- `tipc_ib_addr2msg()` copies the raw InfiniBand address into discovery media info.
- `tipc_ib_raw2addr()` converts raw address bytes into `struct tipc_media_addr`, sets media ID, and detects broadcast by comparing with the bearer's broadcast address.
- `tipc_ib_msg2addr()` delegates to the raw converter.
- `ib_media_info` is the `struct tipc_media` descriptor for `"ib"`.

## Control flow
TIPC bearer registration uses `ib_media_info`. Address conversions are invoked by discovery and bearer code: raw device addresses or discovery payloads become `struct tipc_media_addr`, local media addresses are serialized for discovery, and diagnostics use the formatter. Send and media enable/disable operations are delegated to shared layer-2 helpers.

## Dependencies
The file depends on `<linux/if_infiniband.h>`, `core.h`, and `bearer.h`. It uses `INFINIBAND_ALEN`, common TIPC layer-2 helper callbacks, and bearer broadcast address state.

## Integration points
- Discovery uses media address serialization/deserialization through the callback table.
- Bearer setup uses priority, tolerance, window defaults, type ID, hardware address length, and name from `ib_media_info`.
- Shared L2 functions provide packet transmission and device enable/disable behavior.

## Risks
- Unlike Ethernet, `addr2msg()` does not write a TIPC media type preamble; message conversion must match this media-specific encoding.
- Broadcast detection relies on the bearer's configured `bcast_addr`, not a generic address predicate.
- `addr2str()` requires a 60-byte buffer; too-small buffers return failure.

## Test/build signals
- Build with InfiniBand headers and TIPC IB media enabled.
- Discovery tests should verify raw/message round trips, broadcast detection from bearer state, and string formatting buffer checks.
