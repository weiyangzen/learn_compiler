# Research: sources/linux/net/netfilter/xt_NETMAP.c

## Purpose
`xt_NETMAP.c` implements the `NETMAP` target, performing one-to-one NAT mapping between address ranges while preserving host bits.

## Important APIs/Data Structures
IPv4 uses `struct nf_nat_ipv4_multi_range_compat`; IPv6 uses `struct nf_nat_range2`. Runtime computes a netmask from min/max range addresses, combines it with the packet source or destination address, and calls `nf_nat_setup_info()`.

## Control Flow
For prerouting/local-out hooks it maps destination addresses; for postrouting/local-in it maps source addresses. Checkentry requires `NF_NAT_RANGE_MAP_IPS`, validates IPv4 rangesize, and acquires conntrack support. Destroy releases conntrack.

## Dependencies
The file depends on x_tables, nf_nat, conntrack, IPv4/IPv6 headers, and hook-to-manipulation mapping.

## Integration Points
It registers `NETMAP` in the nat table for IPv4 and IPv6 at prerouting, postrouting, local-out, and local-in hooks.

## Risks
The computed netmask comes from `min ^ max`; invalid ranges may create surprising mappings. Runtime assumes conntrack is present after checkentry. Hook direction determines whether source or destination is rewritten.

## Test/Build Signals
Build NAT and IPv6 variants. Test valid/invalid MAP_IPS, single IPv4 range enforcement, DNAT and SNAT hook behavior, IPv6 prefix mapping, and teardown reference balancing.
