# Research: sources/linux/net/ipv4/fib_trie.c

## Purpose
`fib_trie.c` implements the IPv4 Forwarding Information Base table using a level-compressed trie. It owns route insertion, lookup, deletion, flushing, notifier replay, table allocation/freeing, netlink route dumping, hardware offload flag updates, optional trie statistics, and procfs views for `fib_trie`, `fib_triestat`, and legacy `route`.

## Important APIs and Data Structures
- `struct key_vector` is the common trie node view. Leaves use `leaf` hlist heads of `struct fib_alias`; internal tnodes use the flexible `tnode[]` child array.
- `struct tnode` wraps a key vector with RCU lifetime, parent pointer, and child occupancy accounting.
- `struct trie` embeds the root key vector and optional per-CPU statistics.
- `struct fib_alias` entries are stored in leaf hlist order by suffix length, table ID, DSCP, and priority.
- Major external APIs include `fib_table_insert()`, `fib_table_lookup()`, `fib_table_delete()`, `fib_table_flush()`, `fib_table_flush_external()`, `fib_table_dump()`, `fib_trie_table()`, `fib_trie_unmerge()`, `fib_free_table()`, `fib_notify()`, `fib_info_notify_update()`, `fib_alias_hw_flags_set()`, `fib_trie_init()`, `fib_proc_init()`, and `fib_proc_exit()`.

## Control Flow
Allocation starts with `fib_trie_init()` creating slab caches for aliases and trie leaves. `fib_trie_table()` allocates a `fib_table`, optionally sharing an alias table's backing trie, and initializes a root key vector at position `KEYLENGTH`.

Insert flow in `fib_table_insert()` creates or finds `fib_info`, locates the matching leaf with `fib_find_node()`, searches ordered aliases with `fib_find_alias()`, handles exclusive/create/append/replace netlink semantics, allocates a new `fib_alias` when needed, inserts the alias or leaf with `fib_insert_alias()` / `fib_insert_node()`, sends notifier events for visible route replacements, flushes route cache, and emits rtnetlink messages. Trie structure changes push suffix lengths upward and call `trie_rebalance()`.

Lookup flow in `fib_table_lookup()` performs longest-prefix search in three phases: descend toward the best leaf, backtrack through stored parent/cindex state when a path fails, and scan leaf aliases for DSCP, scope, route type, live `fib_info`, nexthop validity, and link-state constraints. Successful lookup fills `struct fib_result` with prefix, prefix length, selected nexthop, route type/scope/DSCP, fib_info, table, and alias head.

Delete and flush flows remove matching aliases, send notifier/rtnetlink messages, update default route counts, release `fib_info`, remove empty leaves, update suffix state, and resize/collapse parent nodes. Full table freeing walks the trie bottom-up and RCU-frees aliases and nodes.

Trie balancing uses `inflate()`, `halve()`, and `collapse()` based on occupancy thresholds. These operations replace tnodes under RTNL, repair parent pointers, update child accounting, and free old nodes after RCU grace. `sysctl_fib_sync_mem` throttles deferred node freeing by forcing `synchronize_net()` after enough memory is queued.

Dump and procfs flows walk leaves with `leaf_walk_rcu()` or depth-first iterators, serialize netlink route entries with filters, replay notifier state, collect stats, and render legacy `/proc/net/route` output.

## Dependencies
- IPv4 FIB core types and helpers from `<net/ip_fib.h>` and `fib_lookup.h`.
- Nexthop and fib_info management: `fib_create_info()`, `fib_release_info()`, `fib_nh_match()`, `fib_info_nhc()`, and nexthop lookup helpers.
- Rtnetlink dump/notification helpers: `fib_dump_info()`, `fib_dump_info_fnhe()`, `rtmsg_fib()`, and `rtnl_notify()`.
- FIB notifier chain through `<net/fib_notifier.h>`.
- RCU, RTNL, slab/vmalloc allocation, procfs seq_file, and tracepoint support.
- Per-netns table hash `net->ipv4.fib_table_hash`.

## Integration Points
- Route netlink operations call insert/delete/dump/flush APIs to mutate and expose IPv4 routing tables.
- The IPv4 route lookup path calls `fib_table_lookup()` under RCU to resolve forwarding decisions.
- Offload drivers can call `fib_alias_hw_flags_set()` to update route offload/trap/failure flags and optionally notify userspace.
- Notifier consumers call `fib_notify()` to replay table state.
- Procfs initialization adds per-net `fib_trie`, `fib_triestat`, and `route` files.
- Shared trie support lets local and main tables temporarily share backing trie state and later split via `fib_trie_unmerge()`.

## Risks
- The trie is updated under RTNL and read under RCU; parent pointer, child pointer, and RCU-free ordering must remain consistent.
- Compression thresholds and suffix propagation affect correctness and performance. A bad `slen` update can break longest-prefix backtracking.
- Alias ordering encodes semantic priority by prefix length, table ID, DSCP, and route priority; insertion or replacement mistakes can change route selection.
- `fib_table_lookup()` has dense backtracking logic with architecture-sensitive bit shifts around `KEYLENGTH`; off-by-one changes can miss routes.
- Shared table/trie unmerge and external flush paths can remove aliases belonging to different table IDs; table ID checks are critical.
- Netlink dump cursors store positions in callback args; cursor bugs can skip or duplicate routes across multipart dumps.

## Test and Build Signals
- Build should cover procfs enabled/disabled and `CONFIG_IP_FIB_TRIE_STATS` enabled/disabled.
- Functional tests should insert, replace, append, delete, and dump routes with varying prefix lengths, DSCP values, priorities, scopes, route types, and table IDs.
- Lookup tests should cover longest-prefix match, backtracking, default route, dead nexthops, link-down nexthops, nexthop objects, blackholes, throw/unreachable/prohibit errors, and `FIB_LOOKUP_NOREF`.
- Stress tests should churn many routes to exercise inflate/halve/collapse, RCU freeing, and `sysctl_fib_sync_mem`.
- Netlink/proc tests should validate route dumps, filtered dumps, notifier replay, offload flag notifications, `/proc/net/fib_trie`, `/proc/net/fib_triestat`, and `/proc/net/route`.
