# Research: sources/linux/net/netfilter/xt_iprange.c

## Purpose
`xt_iprange.c` implements the `iprange` match for arbitrary IPv4 and IPv6 source or destination address ranges.

## Important APIs/data structures
The match uses `struct xt_iprange_mtinfo`, with source/destination min/max addresses and flags. Helpers implement IPv4 and IPv6 ordered comparisons and the family-specific packet match functions. `iprange_mt_reg[]` registers the match for both families.

## Control flow
Packet matching checks the configured source and destination predicates, compares packet addresses against inclusive min/max ranges, and applies per-field inversion. IPv4 uses 32-bit address ordering; IPv6 compares the full 128-bit address.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 header access, and `union nf_inet_addr`-style address storage.

## Integration points
Aliases `ipt_iprange` and `ip6t_iprange` expose the module. It is used where CIDR masks cannot express a desired address interval.

## Risks
Range ordering and inclusive boundaries are easy to misinterpret. IPv6 comparison must preserve full-address ordering, and mixed inversion flags can make userspace rules difficult to audit.

## Test/build signals
Build requires xtables and IPv6 support for the IPv6 registration. Tests should cover source and destination ranges, exact lower/upper boundaries, out-of-range addresses, inversion, IPv4 and IPv6 rules, and userspace alias loading.
