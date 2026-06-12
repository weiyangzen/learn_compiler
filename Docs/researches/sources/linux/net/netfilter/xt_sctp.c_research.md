# Research: sources/linux/net/netfilter/xt_sctp.c

## Purpose
`xt_sctp.c` implements the `sctp` match for SCTP packets, filtering by source/destination port ranges and SCTP chunk type sets.

## Important APIs/data structures
The module consumes `struct xt_sctp_info`, including port ranges, chunk match flags, chunk type bitmaps, and inversion flags. Helpers parse chunk lists and implement all/any/only chunk semantics. `sctp_mt_check()` validates flags and chunk mode.

## Control flow
Packet matching rejects non-initial fragments, reads the SCTP common header, checks port ranges, and optionally walks SCTP chunks to evaluate configured chunk predicates. Checkentry rejects unsupported inversion flags and invalid chunk configuration.

## Dependencies
Dependencies include x_tables, SCTP header definitions, skbuff header access, IPv4/IPv6 registration, and protocol constants.

## Integration points
Aliases `ipt_sctp` and `ip6t_sctp` expose the match. It adds SCTP-aware matching to iptables without generic bytecode rules.

## Risks
Chunk parsing is sensitive to malformed lengths and packet truncation. All/any/only semantics are easy to regress. Fragment handling must fail closed.

## Test/build signals
Build requires SCTP headers and xtables. Tests should cover port ranges, chunk bitmaps, all/any/only modes, inversion flags, invalid configuration rejection, malformed chunks, fragments, truncated headers, and IPv4/IPv6 registration.
