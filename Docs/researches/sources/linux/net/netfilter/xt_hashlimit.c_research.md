# Research: sources/linux/net/netfilter/xt_hashlimit.c

## Purpose
`xt_hashlimit.c` implements the `hashlimit` match, a per-key packet or byte rate limiter. It can limit by source/destination address and port tuples, supports IPv4 and IPv6, and exposes live bucket state through per-network-namespace proc files.

## Important APIs/data structures
Key structures are `struct hashlimit_net`, `struct dsthash_dst`, `struct dsthash_ent`, and `struct xt_hashlimit_htable`. Userspace configuration is normalized into `struct hashlimit_cfg3`; revisions 1, 2, and 3 are handled by `cfg_copy()`. Core helpers include `htable_create()`, `dsthash_find()`, `dsthash_alloc_init()`, `rateinfo_init()`, `rateinfo_recalc()`, `hashlimit_init_dst()`, and `hashlimit_mt_common()`.

## Control flow
Rule insertion validates masks, mode bits, rates, intervals, burst values, and proc names. It then finds or creates a named per-net hash table and increments its refcount. Packet matching derives the configured key from IP headers and optional transport ports, creates or finds the bucket, refreshes expiry, recalculates credits or rate windows, and returns under-limit or inverted over-limit status. Deferred work periodically garbage-collects expired buckets. Rule destruction drops table references and eventually removes proc entries, cancels work, and frees entries via RCU.

## Dependencies
Dependencies include x_tables, IPv4/IPv6 header parsing, procfs/seq_file, pernet operations, RCU hlist operations, delayed work, jhash, random seeds, slab caches, and xt_hashlimit UAPI structs.

## Integration points
The module registers revisioned `hashlimit` matches for IPv4 and optionally IPv6. Per-net proc directories `ipt_hashlimit` and `ip6t_hashlimit` expose bucket state. It integrates with iptables rate-control rules and namespace lifecycle hooks.

## Risks
This is stateful and concurrency-heavy: bucket allocation races, htable refcounts, RCU freeing, proc iteration, and delayed work cancellation must stay balanced. Rate arithmetic must avoid overflow across packet, byte, and rate-match modes. Fragment or extension-header parsing failures hotdrop.

## Test/build signals
Build requires procfs, pernet support, xtables, and optional IPv6 iptables. Tests should cover all revisions, named table reuse, max/size clamping, IPv4/IPv6 masks, port hashing, packet and byte modes, rate-match intervals, inversion, proc output, namespace teardown, GC expiry, and module unload after active rules.
