# Research: sources/linux/net/6lowpan/nhc_ghc_ext_route.c

## Purpose
This module registers the RFC7400 Generic Header Compression identifier for IPv6 Routing Extension headers.

## Important APIs/data structures
- `LOWPAN_GHC_EXT_ROUTE_ID_0` is `0xb2`; mask is `0xfe`.
- `ghc_ext_route` targets `NEXTHDR_ROUTING` and has `NULL` callbacks.
- Module registration uses the shared NHC helper macros.

## Control flow
Initialization registers the descriptor in `lowpan_nexthdr_nhcs`; exit removes it. Compression is unavailable because no compressor is defined. Uncompression can match the encoded ID but returns not supported through `nhc.c`.

## Dependencies
The file depends on `nhc.h`, module lifecycle macros, and IPv6 routing-header constants.

## Integration points
It shares a next-header slot with `nhc_routing.c`. The 6LoWPAN IPHC code interacts with this module only via the NHC registry.

## Risks
No codec logic exists here, so compressed routing-extension packets are not decoded. Registration conflicts with RFC6282 routing placeholder modules must be expected.

## Test/build signals
Successful compilation confirms descriptor syntax. Runtime smoke tests are module load/unload, duplicate registration returning `-EEXIST`, and unsupported receive warnings for matching IDs.
