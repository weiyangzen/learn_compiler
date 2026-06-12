# Research: sources/linux/net/6lowpan/nhc_ghc_ext_dest.c

## Purpose
This file registers the RFC7400 Generic Header Compression identifier for IPv6 Destination Extension headers in the 6LoWPAN NHC registry.

## Important APIs/data structures
- `LOWPAN_GHC_EXT_DEST_ID_0` is `0xb6`; mask is `0xfe`.
- `ghc_ext_dest` targets `NEXTHDR_DEST` and has `NULL` callbacks.
- The module uses `LOWPAN_NHC()` and `module_lowpan_nhc()` from `nhc.h`.

## Control flow
Module initialization registers the descriptor. The central NHC receive path can recognize the RFC7400 destination-extension ID, but no callback means uncompression returns unsupported. Transmit compression checks do not select it because no compressor exists.

## Dependencies
The module depends on `nhc.h`, the 6LoWPAN NHC registry, and IPv6 next-header constants.

## Integration points
It shares the `NEXTHDR_DEST` registration namespace with the RFC6282 destination-options module. The IPHC parser and compressor see it only through `nhc.c`.

## Risks
Registration conflicts are likely if another destination-header NHC descriptor is loaded. Recognition without implementation may turn unknown packets into explicit unsupported packets.

## Test/build signals
Successful module build/load and expected `-EEXIST` behavior under duplicate `NEXTHDR_DEST` registrations are the primary build/runtime signals. Packet tests should confirm unsupported receive handling for the matching ID.
