# Research: sources/linux/net/6lowpan/nhc_ipv6.c

## Purpose
This module registers the RFC6282 NHC identifier for an encapsulated IPv6 header.

## Important APIs/data structures
- `LOWPAN_NHC_IPV6_ID_0` is `0xee`; mask is `0xfe`.
- `nhc_ipv6` targets `NEXTHDR_IPV6` with no callbacks.
- Registration and cleanup use `module_lowpan_nhc()`.

## Control flow
At module initialization the descriptor is registered for the IPv6 next-header value. Compression is not used because the descriptor has no callback. Uncompression recognizes matching bytes but returns not supported.

## Dependencies
The file depends on `nhc.h`, IPv6 next-header constants, and the NHC registry.

## Integration points
It connects to 6LoWPAN IPHC processing through the shared NHC table. It is a placeholder for nested IPv6 next-header compression support.

## Risks
No actual nested IPv6 codec is present. If packets use this compressed form, they will be dropped as unsupported. Future work must be careful to preserve the ID/mask matching semantics.

## Test/build signals
Module build and registration are the main build signals. Runtime tests should check unsupported receive behavior and absence of transmit compression.
