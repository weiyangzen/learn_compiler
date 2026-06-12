# Research: sources/linux/net/netfilter/xt_set.c

## Purpose
`xt_set.c` implements the `set` match and `SET` target, bridging iptables/ip6tables rules to the ipset subsystem.

## Important APIs/data structures
The file consumes revisioned xt_set UAPI structs. `ADT_OPT()` builds `struct ip_set_adt_opt`; `match_set()` delegates to `ip_set_test()`. Target paths call `ip_set_add()` and `ip_set_del()`. `set_matches[]` registers match revisions 0-4, and `set_targets[]` registers target revisions 0-3.

## Control flow
Rule insertion resolves referenced set IDs, validates dimensions, and stores references until destroy. Match execution builds adt options for the configured revision, optionally enabling return-nomatch or counter matching, then tests membership. Target execution performs add/delete operations and revision 3 can map skb mark, priority, or queue from set extensions after hook/table validation.

## Dependencies
Dependencies include x_tables and the ipset core API.

## Integration points
Aliases cover `xt_SET`, `ipt_set`, `ip6t_set`, `ipt_SET`, and `ip6t_SET`. This file is the iptables compatibility layer for ipset, including older ABI revisions.

## Risks
Reference acquisition/release must be exact across add, delete, and map sets. Revision compatibility is broad. skb queue/priority mapping is restricted to safe hooks and the mangle table.

## Test/build signals
Build requires ipset and xtables. Tests should cover all revisions, missing set rejection, dimension errors, add/delete operations, timeouts, counter matches, return-nomatch, skbmark/skbprio/skbqueue mapping, hook restrictions, IPv4/IPv6 rules, and reference cleanup.
