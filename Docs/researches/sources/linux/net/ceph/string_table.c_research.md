# Research: sources/linux/net/ceph/string_table.c

## Purpose

`string_table.c` implements a global intern table for `struct ceph_string`. It deduplicates identical strings in an rbtree, protects the table with a spinlock, and uses krefs plus RCU freeing for lifetime management.

## Important APIs and Data Structures

- `string_tree` is a global `rb_root` keyed by `ceph_compare_string()`.
- `string_tree_lock` serializes tree lookup, insertion, stale-node removal, and release-time erasure.
- `struct ceph_string` contains an rbtree node, kref, length, string bytes, and RCU head.
- `ceph_find_or_create_string()` looks up an interned string, gets a live reference if present, or allocates and inserts a new node.
- `ceph_release_string()` is the kref release callback that erases the node if still linked and frees it with `kfree_rcu()`.
- `ceph_strings_empty()` reports whether the global tree is empty.

## Control Flow

Lookup first walks the rbtree under the spinlock. If it finds a matching node but cannot increment its kref because the refcount is already zero, it erases and clears that stale rb node and proceeds as if absent. If no live node exists, the function allocates a new string outside the lock, initializes the kref and bytes, then retries insertion under the lock. A concurrent inserter may win; in that case this function gets the existing live node, frees its freshly allocated duplicate, and returns the shared string. If a matching zero-ref node is encountered during insertion, it is erased and the insertion loop retries.

Release erases the node under the same spinlock if it remains linked, clears the rb node, then schedules RCU freeing so readers that acquired references safely can finish.

## Dependencies

The file depends on Ceph string table declarations and comparison helpers, kernel rbtrees, spinlocks, krefs, RCU freeing, slab allocation, string/memory helpers, and GFP flags.

## Integration Points

OSD map and request code use interned `ceph_string` values for pool namespaces and other repeated Ceph strings. `ceph_oloc_copy()` and request target copies take references to pool namespace strings; `ceph_oloc_destroy()` drops them. The global table lets repeated namespace strings share one allocation.

## Risks

This is a global table, so incorrect kref use in any caller affects all users. The stale-zero-ref removal path is subtle and depends on holding `string_tree_lock` while checking `kref_get_unless_zero()`. Callers must not mutate interned string bytes. `ceph_strings_empty()` is lockless and is best treated as a diagnostic/test signal rather than a synchronization primitive.

## Test and Build Signals

Build requires rbtree, spinlock, kref, and RCU APIs. Useful tests include repeated creation of the same string returning shared objects, concurrent create/release races, stale zero-ref node replacement, release removing tree entries, pool namespace copy/destroy paths, and `ceph_strings_empty()` after all refs are dropped and RCU callbacks have run.
