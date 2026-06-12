# Research: sources/linux/net/netfilter/xt_REDIRECT.c

## Purpose
`xt_REDIRECT.c` implements the `REDIRECT` NAT target, redirecting connections to the local machine.

## Important APIs/Data Structures
IPv4 rules use `struct nf_nat_ipv4_multi_range_compat`, converted to `struct nf_nat_range2`. IPv6 rules use `struct nf_nat_range2` directly. Runtime delegates to `nf_nat_redirect_ipv4()` or `nf_nat_redirect_ipv6()`.

## Control Flow
Checkentry rejects explicit mapped IP ranges, validates the IPv4 range count, and acquires conntrack support. Runtime constructs the redirect range for IPv4 or passes IPv6 target data through, then calls the nf_nat redirect helper for the current hook. Destroy releases conntrack support.

## Dependencies
The file depends on x_tables, nf_nat redirect helpers, conntrack namespace references, IPv4/IPv6 netfilter hooks, and address configuration headers.

## Integration Points
It registers `REDIRECT` in the nat table for IPv4 and IPv6 at prerouting and local-out hooks.

## Risks
Explicit `MAP_IPS` is invalid because redirect chooses local addresses. Hook restrictions are important: redirect is only valid before routing to the final destination. Conntrack reference balancing is required.

## Test/Build Signals
Build with NAT and IPv6 variants. Test prerouting/local-out redirects, invalid MAP_IPS/rangesize, IPv4/IPv6 port ranges, and destroy-time conntrack release.
