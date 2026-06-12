# Research: sources/linux/net/netfilter/xt_nat.c

## Purpose
`xt_nat.c` implements xtables `SNAT` and `DNAT` targets for the `nat` table, adapting revisioned userspace range formats to the NAT core.

## Important APIs/data structures
The file handles legacy `struct nf_nat_ipv4_multi_range_compat`, `struct nf_nat_range`, and current `struct nf_nat_range2`. Helpers include `xt_nat_checkentry_v0()`, `xt_nat_checkentry()`, `xt_nat_destroy()`, `xt_nat_convert_range()`, and SNAT/DNAT target functions for revisions 0, 1, and 2.

## Control flow
Rule insertion pins conntrack/NAT support and rejects legacy multi-range rules with more than one range. Packet target execution obtains the conntrack entry, warns if it is not in a state valid for NAT setup, converts range data when needed, and calls `nf_nat_setup_info()` for source or destination manipulation.

## Dependencies
Dependencies include x_tables, `nf_conntrack`, `nf_nat`, skbuffs, and NAT hook definitions.

## Integration points
Targets are restricted to the `nat` table: SNAT in postrouting/local-in and DNAT in prerouting/local-out. Aliases expose IPv4 and IPv6 SNAT/DNAT target names.

## Risks
NAT setup is only valid for initial conntrack states and correct hook placement. Legacy ABI conversion must preserve old userspace behavior while filling modern `nf_nat_range2` fields.

## Test/build signals
Build requires NAT and conntrack. Tests should cover all target revisions, legacy multi-range rejection, conntrack get/put balance, hook/table restrictions, IPv4/IPv6 aliases, and valid versus invalid conntrack states.
