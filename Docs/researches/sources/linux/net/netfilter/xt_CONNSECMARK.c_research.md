# Research: sources/linux/net/netfilter/xt_CONNSECMARK.c

## Purpose
`xt_CONNSECMARK.c` implements the `CONNSECMARK` target, copying security marks between packets and their conntrack entries.

## Important APIs/Data Structures
It consumes `struct xt_connsecmark_target_info` with modes `CONNSECMARK_SAVE` and `CONNSECMARK_RESTORE`. It uses `nf_ct_get()` to find connections and `nf_conntrack_event_cache(IPCT_SECMARK, ct)` when saving a new connection secmark.

## Control Flow
SAVE copies `skb->secmark` to `ct->secmark` only if the packet is marked and the connection is not. RESTORE copies `ct->secmark` to the skb only if the skb is currently unmarked. Checkentry restricts use to mangle or security tables, validates mode, and acquires conntrack support; destroy releases it.

## Dependencies
The file depends on x_tables, skb secmark support, nf_conntrack, and conntrack event cache support.

## Integration Points
It registers `CONNSECMARK` for IPv4 and optional IPv6. It is intended to pair with the `SECMARK` target and conntrack-aware security policy.

## Risks
Rules outside conntracked paths do nothing at runtime. Save is one-shot for existing connection secmarks, so rule order matters. Conntrack references must be released in destroy.

## Test/Build Signals
Build with conntrack and security mark support. Test mangle/security table insertion, invalid modes, save/restore behavior across packet directions, and conntrack event generation.
