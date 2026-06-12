# Research: sources/linux/net/ipv6/ip6_fib.c

## Purpose
`ip6_fib.c` implements the IPv6 forwarding information database: table allocation, radix-tree route insertion/deletion/lookup support, route dumping, route walkers, notifier emission, garbage collection, namespace lifecycle, and `/proc/net/ipv6_route` iteration.

## Important APIs/Data Structures
The central structures are `struct fib6_table`, `struct fib6_node`, `struct fib6_info`, `struct fib6_walker`, and `struct fib6_cleaner`. Per-net IPv6 state owns the table hash, main/local tables, walker list, GC timer, route stats, and notifier state.

Public or cross-file APIs include `fib6_info_alloc()`, `fib6_info_destroy_rcu()`, `fib6_new_table()`, `fib6_get_table()`, `fib6_lookup()` in non-multiple-table builds, `fib6_tables_seq_read()`, notifier wrappers, `fib6_tables_dump()`, `fib6_metric_set()`, `fib6_add()`, `fib6_node_lookup()`, `fib6_locate()`, `fib6_del()`, `fib6_clean_all()`, `fib6_clean_all_skip_notify()`, `fib6_age_exceptions()`, `fib6_run_gc()`, `fib6_init()`, and `fib6_gc_cleanup()`.

## Control Flow
Namespace init allocates route stats, table hash, main and optional local tables, initializes locks/timers/walker lists, and links base tables. Route addition descends or splits the radix tree with `fib6_add_1()`, optionally creates source-prefix subtrees, then inserts or replaces route info in metric order through `fib6_add_rt2node()` or nexthop-aware `fib6_add_rt2node_nh()`. Successful adds update serial numbers up to the root, maintain ECMP sibling lists, notify listeners, and enqueue expiring routes for GC.

Route deletion finds the route in its node, removes it from the leaf chain, updates ECMP sibling state, adjusts active walkers, repairs or collapses empty radix nodes with `fib6_repair_tree()`, purges exception/per-CPU cached routes, emits delete or replace notifications, and releases the route reference.

Dumping and proc iteration use `fib6_walker` state machines that traverse subtree, left, right, current leaf, and parent states. Walkers are linked into a per-net list so add/delete/repair can adjust their position while the tree mutates.

Garbage collection walks table GC lists, expires routes with `RTF_EXPIRES`, ages exception tables, reschedules the per-net timer when more work remains, and removes routes by calling `fib6_del()`.

## Dependencies
The file depends on IPv6 route structures, nexthop infrastructure, lwtunnel references, inet peer storage, fib notifier infrastructure, rtnetlink dump machinery, RCU, spin/rw locks, timers, slab caches, and optional source-prefix subtrees, multiple tables, procfs, and BPF iterator support.

## Integration Points
`ip6_route.c` and other routing code call into FIB add/delete/lookup and metrics helpers. Rtnetlink `RTM_GETROUTE` dumps route tables through `inet6_dump_fib()`. Fib notifier clients receive route replace/append/delete events. `/proc/net/ipv6_route` and optional BPF iterators expose route iteration.

## Risks
The radix tree stores dummy leaf references in intermediate nodes; deletion must replace those references before releasing routes. Walker adjustment is essential because dumps and cleaners can run while routes are added or removed. ECMP sibling counters and lists must stay synchronized or `BUG_ON()` checks can fire. Nexthop-backed routes require extra locking around nexthop lists. GC and explicit deletion share the same tree mutation paths, so lock ordering around table locks and GC locks matters.

## Test/Build Signals
Build signals include IPv6 route code with combinations of multiple tables, source subtrees, procfs, nexthop, and BPF iterator options. Runtime signals include route add/replace/delete, ECMP route updates, source-specific routes, route dumps during mutation, namespace teardown, route expiration, PMTU/exception aging, notifier callbacks, and `/proc/net/ipv6_route` reads.
