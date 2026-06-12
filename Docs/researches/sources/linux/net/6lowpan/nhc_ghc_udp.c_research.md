# Research: sources/linux/net/6lowpan/nhc_ghc_udp.c

## Purpose
This module registers the RFC7400 Generic Header Compression identifier range for UDP, distinct from the RFC6282 UDP codec implemented in `nhc_udp.c`.

## Important APIs/data structures
- `LOWPAN_GHC_UDP_ID_0` is `0xd0`; mask is `0xf8`.
- `ghc_udp` targets `NEXTHDR_UDP` with no callbacks.
- The descriptor is installed through `module_lowpan_nhc()`.

## Control flow
On load, the descriptor attempts to occupy the UDP next-header slot. If successful, transmit compression is still unavailable because `compress` is `NULL`, and receive of matching RFC7400 GHC UDP IDs returns unsupported.

## Dependencies
It depends on `nhc.h`, module support, and `NEXTHDR_UDP`.

## Integration points
This file competes directly with `nhc_udp.c` for the `NEXTHDR_UDP` registry entry. In a configuration where both are modules, load order determines whether the functional RFC6282 UDP codec or this placeholder can register.

## Risks
The main risk is occupying the UDP NHC slot without providing UDP compression or uncompression. That can disable the working RFC6282 UDP codec if loaded first.

## Test/build signals
Build success is straightforward. Runtime tests should explicitly load this alongside `nhc_udp.c` to verify duplicate registration behavior and ensure packet paths report unsupported rather than silently corrupting data.
