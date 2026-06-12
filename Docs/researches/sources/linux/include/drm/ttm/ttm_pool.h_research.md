# Research: sources/linux/include/drm/ttm/ttm_pool.h

## Purpose
Defines the TTM page pool used to allocate and recycle TT backing pages across caching modes, allocation orders, NUMA nodes, and device DMA constraints.

## Important APIs/Data Structures
`struct ttm_pool_type` represents one order/caching pool with an LRU list. `struct ttm_pool` stores device, NUMA node, allocation flags, and per-caching arrays of order pools. APIs allocate/free TT pages, initialize/finalize pools, dump debugfs state, back up/drop/restore TT pages, and initialize/finalize the global pool manager.

## Control Flow
A device initializes a pool, TT population calls `ttm_pool_alloc`, unpopulation returns pages with `ttm_pool_free`, shrink/debug paths inspect LRUs, and backup/restore helpers preserve TT contents under memory pressure.

## Dependencies
Depends on Linux mmzone, lockless list, spinlock, list_lru, TTM caching, TT, operation context, and backup flag declarations.

## Integration Points
Integrates TT page allocation with TTM global memory pressure handling, debugfs reporting, and backup support.

## Risks
Pool arrays are indexed by caching type and order, so enum/count drift is dangerous. DMA flags and NUMA node choices must match device constraints.

## Test/Build Signals
Build signals are pool API compatibility. Runtime signals include successful TT population, page reuse under load, debugfs output, and backup/restore success.
