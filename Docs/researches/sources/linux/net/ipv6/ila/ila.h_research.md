# Research: sources/linux/net/ipv6/ila/ila.h

## Purpose
`ila.h` defines the shared internal ABI for IPv6 Identifier Locator Addressing. It describes the locator/identifier split of an IPv6 address, checksum-adjustment parameters, per-net ILA xlat state, and declarations shared by ILA main, lightweight tunnel, common update, and xlat code.

## Important APIs/data structures
`struct ila_locator` is the high 64-bit locator half. `struct ila_identifier` is the low 64-bit identifier half with bitfields for type and checksum-neutral flag. `struct ila_addr` overlays an IPv6 address with locator/identifier views. `struct ila_params` carries locator replacement state, checksum mode, identifier type, and precomputed checksum diff. `struct ila_net` stores xlat rhashtable state and bucket locks.

## Control flow
The header has no runtime flow, but inline helpers convert `struct in6_addr` to `struct ila_addr`, compute 64-bit checksum diffs, and test whether the checksum-neutral bit is set. It declares init/fini hooks, generic-netlink handlers, and locator update helpers used by implementation files.

## Dependencies
Dependencies include endian bitfield definitions, IPv6 address types, checksum helpers, generic netlink, rhashtable state, skbuff types, and UAPI constants from `uapi/linux/ila.h`.

## Integration points
`ila_common.c` implements checksum and locator updates from this interface. `ila_lwt.c` consumes `struct ila_params` for route-based translation. `ila_main.c` exports generic-netlink family state. The unlisted `ila_xlat.c` is declared here as the mapping-table provider.

## Risks
The identifier bitfield layout is endian-sensitive and must match wire-format expectations. `struct ila_addr` aliasing assumes the IPv6 address layout is exactly two 64-bit halves. Checksum-neutral flag handling must stay consistent across route-output and xlat translation paths.

## Test/build signals
Build signals include successful inclusion from all ILA objects and availability of endian bitfield macros. Tests should validate locator/identifier overlay layout, checksum diff calculation, checksum-neutral bit interpretation on both endian variants, and per-net `ila_net_id` access.
