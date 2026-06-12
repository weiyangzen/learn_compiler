# Research: sources/linux/lib/sg_pool.c

## Purpose
`sg_pool.c` provides a mempool-backed allocator for chained scatterlist tables. It exists for contexts where SG table allocation must be reliable under memory pressure, using pre-created slab caches and small mempools.

## Important APIs/Data Structures
- `struct sg_pool` records the chunk size, slab cache name, `kmem_cache`, and `mempool_t`.
- `sg_pool_index()` maps an SG entry count to the smallest supported pool size.
- `sg_alloc_table_chained()` allocates an SG table using `__sg_alloc_table()` and `sg_pool_alloc()`.
- `sg_free_table_chained()` frees tables using `__sg_free_table()` and `sg_pool_free()`.
- `sg_pool_init()` creates caches/pools at `subsys_initcall` time.

## Control Flow
Initialization builds a fixed set of pool sizes: 8, 16, optionally 32/64/128, and `SG_CHUNK_SIZE`, with compile-time checks bounding `SG_CHUNK_SIZE`. Allocation handles a caller-provided first chunk when it can contain all entries or when it can seed the chained allocation. If the first chunk is too small to chain safely, it is ignored. Freeing skips if all entries fit in the caller-provided first chunk; otherwise it delegates chained cleanup to the generic scatterlist free path.

## Dependencies
The file depends on `linux/scatterlist.h`, mempool, slab caches, initcall ordering, `SG_CHUNK_SIZE`, and the allocation/free primitives in `scatterlist.c`.

## Integration Points
This is a support allocator for subsystems that already use `struct sg_table` but need mempool semantics. It plugs into the generic SG allocation API through allocator callback arguments, so table layout and chaining semantics remain identical to `scatterlist.c`.

## Risks
`sg_alloc_table_chained()` assumes the caller's `first_chunk` and `nents_first_chunk` accurately describe writable storage. The special handling for `nents_first_chunk <= 1` is subtle because a one-entry first chunk cannot carry a chain pointer. Init failure cleanup iterates over all pools and destroys possibly NULL members, relying on those destroy helpers tolerating NULL.

## Test/Build Signals
Build signals include `SG_CHUNK_SIZE` configuration and successful `subsys_initcall()` pool creation. Runtime tests should allocate/free with all pool sizes, with and without first chunks, and under GFP_ATOMIC pressure. There is no direct selftest in the listed files.
