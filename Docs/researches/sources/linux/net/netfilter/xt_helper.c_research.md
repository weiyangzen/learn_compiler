# Research: sources/linux/net/netfilter/xt_helper.c

## Purpose
`xt_helper.c` implements the `helper` match for conntrack helper-associated related connections. It allows rules to match traffic handled by a named conntrack helper.

## Important APIs/data structures
The match uses `struct xt_helper_info`, including helper name and inversion flag. The key function is `helper_mt()`, with `helper_mt_check()` and `helper_mt_destroy()` managing conntrack namespace references. `helper_mt_reg` registers the match.

## Control flow
At rule insertion, `helper_mt_check()` pins conntrack support. During packet matching, the code gets the packet conntrack entry, follows master connection state when appropriate, retrieves the helper via conntrack helper APIs, compares the helper name prefix, and applies inversion.

## Dependencies
The file depends on x_tables, `nf_conntrack`, `nf_conntrack_core`, and `nf_conntrack_helper`.

## Integration points
It registers aliases `ipt_helper` and `ip6t_helper`. It is used by firewall rules that need to distinguish helper-created related flows such as protocol data channels.

## Risks
Matching relies on helper assignment and naming, both of which are external to this file. Missing conntrack state or helper metadata changes match behavior. Prefix-style helper name matching must remain compatible with userspace expectations.

## Test/build signals
Build requires conntrack helper support. Tests should cover no conntrack, conntrack without helper, named helper matches, inversion, related/master flows, IPv4 and IPv6 rule insertion, and get/put balance on destroy.
