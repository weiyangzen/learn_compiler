# Research: sources/linux/net/ipv6/ila/ila_common.c

## Purpose
`ila_common.c` implements shared ILA address translation primitives. It updates an IPv6 destination locator and adjusts checksums according to the configured ILA checksum mode.

## Important APIs/data structures
The public functions are `ila_init_saved_csum()` and `ila_update_ipv6_locator()`. They operate on `struct ila_params`, `struct ila_addr`, IPv6 headers, and transport checksums. Internal helpers compute checksum differences, adjust checksum-neutral formatted or unformatted identifiers, and update TCP/UDP/ICMPv6 checksums.

## Control flow
`ila_init_saved_csum()` precomputes a locator-to-locator-match diff when a match locator is known. `ila_update_ipv6_locator()` examines `p->csum_mode`: it may adjust the transport checksum, modify the identifier checksum-neutral field in formatted mode, update the adjustment word without formatting, or do nothing. After checksum handling, it writes `p->locator` into the destination address locator half.

## Dependencies
Dependencies include IPv6 headers, skbuff pull checks, TCP/UDP/ICMPv6 header layouts, checksum helpers, IP6 FIB/lwtunnel includes, and ILA UAPI checksum mode constants.

## Integration points
`ila_lwt.c` calls `ila_update_ipv6_locator()` for route-output and route-input lightweight tunnel translation. Xlat mapping code outside this subset is also declared to use the same common helpers.

## Risks
Checksum adjustment only directly handles non-extension-header TCP, UDP, and ICMPv6 next headers. Packets with extension headers before transport may need other handling. Formatted checksum-neutral mode warns if SIR input already has the neutral bit set, and wrong mode selection can corrupt transport checksums.

## Test/build signals
Build signals are successful linkage into `ila.o`. Tests should cover each checksum mode, TCP/UDP/ICMPv6 checksum adjustment, UDP zero-to-`CSUM_MANGLED_0` behavior, SIR-to-ILA and ILA-to-SIR neutral flag transitions, locator-match precomputed diffs, and packets too short for transport headers.
