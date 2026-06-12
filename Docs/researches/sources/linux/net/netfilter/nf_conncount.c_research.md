# Research: sources/linux/net/netfilter/nf_conncount.c

## Purpose
`nf_conncount.c` maintains per-key connection counts for netfilter users such as connection-limit matching. It stores tuples associated with arbitrary keys, looks up the live conntrack table to avoid counting stale or closed entries, and garbage-collects empty key nodes.

## Important APIs/Data Structures
`struct nf_conncount_tuple` stores a saved tuple, conntrack zone, originating CPU, and insertion jiffies. `struct nf_conncount_rb` is an rbtree node holding one key and a `struct nf_conncount_list`. `struct nf_conncount_data` owns 256 rbtree roots, per-key length, net namespace, pending GC bitmap, and a work item.

Public APIs include `nf_conncount_init()`, `nf_conncount_destroy()`, `nf_conncount_count_skb()`, `nf_conncount_add_skb()`, `nf_conncount_gc_list()`, `nf_conncount_list_init()`, and `nf_conncount_cache_free()`. Slab caches back both rbtree nodes and tuple entries.

## Control Flow
`nf_conncount_count_skb()` hashes the caller-provided key with `jhash2()` and searches the matching rbtree. If the key exists, it adds or refreshes the skb tuple in the list, returning the current count. If not, `insert_tree()` allocates a new rb node and tuple record, inserts it under the bucket lock, and returns one.

Tuple insertion first tries to use an skb-attached conntrack; otherwise it parses a tuple from the skb and looks it up. Existing list entries are checked via `nf_conntrack_find_get()`. Missing entries are evicted once they are old enough or were created on the same CPU; TCP entries in TIME_WAIT or CLOSE are also removed. GC can run opportunistically while searching or asynchronously through `tree_gc_worker()`, which scans pending trees and removes empty rb nodes with RCU-delayed freeing.

## Dependencies
This file depends on conntrack tuple parsing and lookup, TCP conntrack state definitions, zones, rbtrees, RCU, spinlocks, workqueues, jhash, random seeding, and skb/network-header helpers.

## Integration Points
Consumers create an `nf_conncount_data` object for a namespace and key width, then call `nf_conncount_count_skb()` from rule evaluation while holding an RCU read lock. The code integrates with conntrack state rather than owning connection lifetime itself; saved tuples are only cached hints that are validated against the global conntrack table.

## Risks
Correctness depends on avoiding duplicates while entries are still unconfirmed and on not evicting just-created entries too aggressively. Locking spans per-list locks and per-rbtree-bucket locks, so ordering must remain stable. The rbtree traversal uses RCU and can observe nodes being emptied by insertion-side GC. Count overflow and allocation failures hotdrop by returning zero in some paths. The source has duplicated assignments and a visibly odd brace region in `count_tree()`/GC code, which are worth treating as build-signal areas.

## Test/Build Signals
Build signals include successful module initialization of both slab caches and clean module exit. Runtime tests should cover key length validation, repeated packets for the same tuple, concurrent inserts for the same key, TCP close/TIME_WAIT eviction, net namespace teardown, empty-node GC, and behavior when the conntrack table is under pressure or returns stale/missing entries.
