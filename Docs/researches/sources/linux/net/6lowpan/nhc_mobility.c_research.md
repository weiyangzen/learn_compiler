# Research: sources/linux/net/6lowpan/nhc_mobility.c

## Purpose
This file registers the RFC6282 NHC identifier for IPv6 Mobility headers.

## Important APIs/data structures
- `LOWPAN_NHC_MOBILITY_ID_0` is `0xe8`; mask is `0xfe`.
- `nhc_mobility` targets `NEXTHDR_MOBILITY` and has no callbacks.
- The module lifecycle is handled by the common `module_lowpan_nhc()` macro.

## Control flow
Module init registers the descriptor in the central NHC table. Compression remains unavailable because `compress` is `NULL`. Receive matching can identify the NHC byte but returns unsupported due to a missing uncompressor.

## Dependencies
The module depends on `nhc.h` and the IPv6 mobility next-header constant.

## Integration points
It plugs into 6LoWPAN IPHC via `nhc.c` and is otherwise isolated.

## Risks
This is a placeholder, not a codec. It may consume the `NEXTHDR_MOBILITY` slot and reject packets that could otherwise be handled by a future implementation.

## Test/build signals
Build/load tests validate macro expansion and registration. Packet tests should assert `-ENOTSUPP` for matching compressed Mobility header IDs.
