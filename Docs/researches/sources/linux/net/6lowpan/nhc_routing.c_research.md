# Research: sources/linux/net/6lowpan/nhc_routing.c

## Purpose
This file registers the RFC6282 NHC identifier for IPv6 Routing headers.

## Important APIs/data structures
- `LOWPAN_NHC_ROUTING_ID_0` is `0xe2`; mask is `0xfe`.
- `nhc_routing` targets `NEXTHDR_ROUTING`.
- Compression and uncompression callbacks are `NULL`.

## Control flow
The module registers its descriptor at load and unregisters at exit. The NHC dispatcher can match its ID on receive but reports the header as not implemented. Transmit compression is not selected.

## Dependencies
The implementation depends on `nhc.h`, module infrastructure, and the routing next-header value.

## Integration points
It shares the routing next-header registry slot with the RFC7400 routing extension descriptor. The central 6LoWPAN NHC code owns all runtime dispatch.

## Risks
The file offers recognition without transformation. Duplicate registration and unsupported packet handling are the main behavioral concerns.

## Test/build signals
Build/load success, duplicate registration behavior, and receive warning paths are sufficient validation signals for this descriptor-only module.
