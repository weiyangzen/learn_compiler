# Research: sources/linux/net/netfilter/xt_dccp.c

## Purpose
`xt_dccp.c` implements the `dccp` xtables match for DCCP packets. It filters on source/destination port ranges, DCCP packet type, and DCCP option presence.

## Important APIs/data structures
The module consumes `struct xt_dccp_info` from `xt_dccp.h`. Important helpers perform range tests, type tests, option scans, and the main `dccp_mt()` packet matcher. `dccp_mt_check()` validates inversion flags and DCCP type masks. `dccp_mt_reg[]` registers IPv4 and IPv6 matches with `.proto = IPPROTO_DCCP`.

## Control flow
At packet time the match rejects non-initial fragments, reads the DCCP header via `skb_header_pointer()`, validates the header length, then evaluates configured port, type, and option predicates. Option matching scans the variable-length DCCP options region and sets `par->hotdrop` when a required header fragment is unavailable.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 iptables registration, skbuff header access, and DCCP protocol header definitions.

## Integration points
The aliases `ipt_dccp` and `ip6t_dccp` bind the module to userspace. It integrates with protocol-specific x_tables dispatch through the registered DCCP protocol number.

## Risks
Transport option parsing is sensitive to malformed lengths and fragments. The match must preserve hotdrop behavior for tiny or evasive packets. Any DCCP header layout or userspace ABI change would require careful revision handling.

## Test/build signals
Build requires DCCP header definitions and xtables. Tests should cover valid/invalid invflags, source and destination port ranges, packet type masks, option present/absent behavior, fragments, tiny headers, and IPv4/IPv6 registration.
