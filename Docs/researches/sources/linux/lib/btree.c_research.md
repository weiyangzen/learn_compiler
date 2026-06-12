# Research: sources/linux/lib/btree.c

## Purpose
`btree.c` implements a simple in-memory B+Tree for sparse pointer storage keyed by 32-bit, 64-bit, native-long, or 128-bit keys.

## Important APIs and Data Structures
- Public geometries: `btree_geo32`, `btree_geo64`, and `btree_geo128`.
- Lifecycle: `btree_init_mempool()`, `btree_init()`, `btree_destroy()`, `btree_alloc()`, and `btree_free()`.
- Operations: `btree_lookup()`, `btree_update()`, `btree_insert()`, `btree_remove()`, `btree_last()`, `btree_get_prev()`, and `btree_merge()`.
- Iteration helpers: `btree_visitor()`, `btree_grim_visitor()`, and visitor adapters for long/32/64/128-bit keys.
- `struct btree_geo` defines key length, pair count, and key storage words per node.

## Control Flow
Initialization creates a mempool and slab cache-backed node allocator. Lookups descend from root to leaf by comparing keys in each node. Insertions grow the tree as needed, find the target level, split full nodes recursively, and insert key/value pairs in sorted order. Removal deletes a pair, shifts entries left, rebalances or shrinks when nodes become sparse, and frees empty nodes. Visitors traverse leaves and optionally reap nodes.

## Dependencies
The file depends on `linux/btree.h`, mempool/slab allocation, cacheline constants, module init/exit, and export support.

## Integration Points
Kernel subsystems can use this as an alternative to radix trees for sparse key spaces. Users choose a geometry matching key width and must not store NULL values.

## Risks
- The implementation assumes external synchronization; no locks are taken around tree mutation.
- NULL values are illegal because NULL also marks empty slots.
- Tree ordering is unusual: lower values are stored to the right, and unused slots are zeroed.
- `btree_destroy()` only frees the root node directly; callers normally need grim traversal or emptying for populated trees.
- Recursive insert/remove/merge paths rely on strict node invariants and can be sensitive to duplicate keys.

## Test/Build Signals
- Build should create the `btree_node` slab cache via module init.
- Tests should insert, lookup, update, remove, merge, iterate, and reverse-walk keys for all supported geometries.
- Edge tests should cover duplicate insert BUG paths, empty trees, root growth/shrink, sparse keys, and non-NULL value enforcement.
