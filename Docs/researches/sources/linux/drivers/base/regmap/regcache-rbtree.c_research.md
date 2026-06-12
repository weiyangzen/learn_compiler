# Research: sources/linux/drivers/base/regmap/regcache-rbtree.c

## Purpose
This file implements the classic rbtree regcache backend. It stores cached values in tree nodes representing contiguous register blocks and uses a bitmap per block to track which register slots are actually present.

## Important APIs/data structures
The main structures are `struct regcache_rbtree_node`, holding a value block, presence bitmap, base register, block length, and rb-node link, and `struct regcache_rbtree_ctx`, holding the tree root and a one-node lookup cache.

Primary operations are `regcache_rbtree_read()`, `regcache_rbtree_write()`, `regcache_rbtree_sync()`, `regcache_rbtree_drop()`, `regcache_rbtree_init()`, `regcache_rbtree_exit()`, and `regcache_rbtree_populate()`. Debugfs support is provided by `rbtree_show()` when enabled.

## Control flow
Lookup first checks the cached last-hit node, then traverses the rb-tree by block range. Writes update an existing block when possible. If the target register is outside all blocks, the backend searches for a nearby block that can be expanded without creating overlap; otherwise it allocates a new node, optionally sized from the readable-range table.

Block expansion happens in `regcache_rbtree_insert_to_block()`, which reallocates the value block and presence bitmap, shifts existing data when extending downward, updates metadata, and then stores the new register value.

Sync walks tree nodes in order, clips each block against the requested sync region, and delegates actual register emission to generic `regcache_sync_block()`. Drop walks affected nodes and clears presence bits over the requested range instead of restructuring the tree.

## Dependencies
This code depends on Linux rbtree support, regmap core helpers from `internal.h`, optional debugfs, and generic synchronization helpers from `regcache.c`.

## Integration points
`regcache.c` selects this backend for `REGCACHE_RBTREE`. Debug builds can inspect cache shape through the optional `rbtree` debugfs file, which reports block ranges, node counts, and approximate memory use.

## Risks
The backend’s correctness depends on never producing overlapping blocks. That is why the write path keeps searching for the closest expandable block instead of stopping at the first candidate. Reallocation and bitmap shifting during block growth are also subtle, especially for downward extension. Performance depends heavily on block locality; pathological sparse patterns produce many tiny nodes.

## Test/build signals
Validation targets include writes that hit the lookup cache, writes that extend blocks on either side, non-overlap guarantees when multiple nearby blocks exist, selective `drop` invalidation, and debugfs reporting under `CONFIG_DEBUG_FS`.
