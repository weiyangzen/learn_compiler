# Research: sources/linux/net/6lowpan/nhc_hop.c

## Purpose
This file registers the RFC6282 NHC identifier for IPv6 Hop-by-Hop Options headers.

## Important APIs/data structures
- `LOWPAN_NHC_HOP_ID_0` is `0xe0`; mask is `0xfe`.
- `nhc_hop` targets `NEXTHDR_HOP` and has no callbacks.
- The module uses the standard NHC descriptor and lifecycle macros.

## Control flow
The descriptor registers at module init. The central dispatcher can match the ID but cannot call a codec, so uncompression returns unsupported. Compression checks reject the header because no compressor is installed.

## Dependencies
The file includes only `nhc.h`, relying on it for IPv6 and module definitions.

## Integration points
It shares the hop-by-hop next-header slot with the RFC7400 generic hop extension descriptor. IPHC processing reaches it through `nhc.c`.

## Risks
This descriptor is metadata only. It can block another `NEXTHDR_HOP` handler from registering and does not decode packets it recognizes.

## Test/build signals
Build/load success, expected duplicate-registration behavior, and receive-side `-ENOTSUPP` are the relevant signals.
