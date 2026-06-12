# Research: sources/linux/net/netfilter/xt_conntrack.c

## Purpose
`xt_conntrack.c` provides the `conntrack` xtables match, a richer successor to the `state` match. It matches packets using conntrack state, status bits, direction, original/reply tuple addresses, protocol, ports, NAT state, and timeout windows.

## Important APIs/data structures
The module consumes revisioned userspace structs `xt_conntrack_mtinfo1`, `xt_conntrack_mtinfo2`, and `xt_conntrack_mtinfo3`. Important helpers include `conntrack_addrcmp()`, tuple address accessors, `ct_proto_port_check()`, `ct_proto_port_check_v3()`, and `conntrack_mt()`. `conntrack_mt_reg[]` registers revisions 1, 2, and 3 for `NFPROTO_UNSPEC`.

## Control flow
On rule insertion, `conntrack_mt_check()` pins conntrack support through `nf_ct_netns_get()`. At packet time `conntrack_mt()` obtains the packet's `nf_conn` and `ctinfo`, derives a state bit including invalid, untracked, SNAT, and DNAT cases, and then evaluates only the configured `match_flags`. Revision 3 dispatches to ranged port comparisons, while earlier revisions compare exact stored tuple port values.

## Dependencies
The implementation depends on x_tables, `nf_conntrack`, IPv6 address masking helpers, and conntrack tuple/status/expiry APIs.

## Integration points
The match is exposed as `ipt_conntrack` and `ip6t_conntrack`. It is also the common policy surface for firewall rules that need NAT awareness or tuple-level conntrack metadata beyond the older `state` module.

## Risks
The boolean expressions combine match and invert flags densely, so precedence mistakes are high impact. Packets with no conntrack entry only satisfy state-only rules. Revision compatibility is important because userspace struct layout and port semantics differ across revisions.

## Test/build signals
Build requires conntrack and xtables. Test signals include insertion of all three revisions, IPv4 and IPv6 address-mask matches, exact and ranged port matches, state/status inversion, expiry ranges, untracked/invalid packets, and namespace get/put cleanup on rule deletion.
