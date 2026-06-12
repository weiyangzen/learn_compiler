# Research: sources/linux/net/6lowpan/nhc_ghc_icmpv6.c

## Purpose
This file registers the RFC7400 Generic Header Compression identifier for ICMPv6 over 6LoWPAN.

## Important APIs/data structures
- `LOWPAN_GHC_ICMPV6_ID_0` is `0xdf`; mask is `0xff`.
- `ghc_icmpv6` targets `NEXTHDR_ICMP` and supplies no callbacks.
- Module lifecycle is generated through `module_lowpan_nhc()`.

## Control flow
Module initialization adds the ICMPv6 descriptor to the NHC registry. Since no compressor is present, transmit compression is not selected. Since no uncompressor is present, receive of the exact matching ID is rejected as not implemented by the central NHC dispatcher.

## Dependencies
The file depends on `nhc.h`, the NHC registry, and the IPv6 ICMP next-header value.

## Integration points
It integrates with IPHC compressed packet parsing via `nhc.c`. Unlike UDP, there is no substantive codec in this file.

## Risks
The exact mask makes matching narrow, but recognized packets still fail because callbacks are missing. Any future ICMPv6 codec must use the same registration slot and avoid duplicate registration.

## Test/build signals
Build and module load should succeed when the NHC framework is present. Runtime validation should include receive of ID `0xdf`, expected `-ENOTSUPP`, and transmit compression remaining unavailable.
