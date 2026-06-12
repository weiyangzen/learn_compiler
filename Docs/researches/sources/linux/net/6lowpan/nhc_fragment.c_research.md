# Research: sources/linux/net/6lowpan/nhc_fragment.c

## Purpose
This module registers the RFC6282 NHC identifier for IPv6 Fragment headers. It provides descriptor metadata only; packet transformation is not implemented here.

## Important APIs/data structures
- `LOWPAN_NHC_FRAGMENT_ID_0` is `0xe4`; mask is `0xfe`.
- `nhc_fragment` targets `NEXTHDR_FRAGMENT` with no reserved uncompressed header length and no callbacks.
- `MODULE_DESCRIPTION` and `module_lowpan_nhc()` define the module identity and lifecycle.

## Control flow
The module load path registers `nhc_fragment` with the central NHC table. Compression checks fail because `compress` is `NULL`. Uncompression can match the ID pattern but returns unsupported from `nhc.c` because `uncompress` is `NULL`.

## Dependencies
The file includes `nhc.h`, using IPv6 next-header constants and the registration macros defined there.

## Integration points
It integrates solely through `lowpan_nhc_add()` and `lowpan_nhc_del()`. It may interact with IPHC processing when fragmented IPv6 extension headers appear in compressed 6LoWPAN packets.

## Risks
The absence of callbacks means this is a recognition placeholder rather than a complete codec. A loaded placeholder can occupy the `NEXTHDR_FRAGMENT` slot and prevent a different implementation for the same next-header value from registering.

## Test/build signals
Build success confirms macro compatibility. Runtime checks should verify registration conflicts are handled, transmit compression reports unavailable, and receive of matching IDs reports not implemented.
