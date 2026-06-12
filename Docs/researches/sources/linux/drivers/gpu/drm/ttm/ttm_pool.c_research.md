# Research: sources/linux/drivers/gpu/drm/ttm/ttm_pool.c

## Purpose
This file implements TTM's page pool allocator. It pools pages by caching mode, allocation order, DMA allocation mode, DMA32 requirement, and NUMA node; populates and frees `ttm_tt` page vectors; supports partial shmem backup/restore; exposes shrinker/debugfs hooks; and initializes/finalizes global pool state.

## Important APIs/Data Structures
Exported APIs include `ttm_pool_alloc()`, `ttm_pool_restore_and_alloc()`, `ttm_pool_free()`, `ttm_pool_drop_backed_up()`, `ttm_pool_backup()`, `ttm_pool_init()`, `ttm_pool_fini()`, optional `ttm_pool_debugfs()`, `ttm_pool_mgr_init()`, and `ttm_pool_mgr_fini()`. Important internal structures are `struct ttm_pool_dma`, `struct ttm_pool_alloc_state`, and `struct ttm_pool_tt_restore`. Global state includes per-order global write-combined/uncached pools, DMA32 variants, `allocated_pages[]`, `pool_node_limit[]`, a global shrinker list, `mm_shrinker`, and `pool_shrink_rwsem`.

## Control Flow
Allocation initializes a page-vector cursor, chooses the highest feasible order, tries a matching pool type first, falls back to system or DMA allocation, stages caching transitions, maps DMA addresses when requested, and commits multi-order pages into TT page and DMA arrays. If restoring from backup, it keeps resumable restore state, copies backed-up handles or retained pages into newly allocated pages, drops completed backup handles, and can resume after interruption. Freeing walks page ranges, drops backup handles, unmaps DMA addresses, returns eligible pages to pool LRUs, or frees them to the system, then shrinks pools beyond per-node limits. Backup can either purge pages directly or replace page pointers with shmem handles, including partial backup on allocation/writeout failures.

## Dependencies
The file depends on Linux page allocation, DMA mapping/coherent allocation, list-LRU, shrinker, NUMA, highmem clearing, debugfs, optional x86 cache attribute changes, optional fault injection, TTM backup helpers, TT flags/helpers, BO/resource interfaces, and pool flag helpers from `ttm_pool_internal.h`.

## Integration Points
`ttm_tt_populate()` and BO population paths use this allocator for backing pages. `ttm_bo_shrink()` and swapout paths use backup/purge flows. `ttm_device.c` initializes global pool managers and per-device pools. KUnit pool tests inspect allocation order, DMA metadata, pool reuse, and finalization.

## Risks
The most delicate area is partial backup/restore: TT page arrays can contain page pointers, backup handles, zero handles, and partially restored pages at the same time. DMA allocation abuses parts of the DMA API to recover `struct page` from coherent virtual addresses, noted by the source as needing rework. Cache attribute transitions must be undone before pages return to the system. Shrinker and pool finalization require synchronization so no shrinker frees per-device pool memory after teardown. `page->private` carries either order or DMA metadata depending on allocation mode.

## Test/Build Signals
Direct coverage comes from `ttm_pool_test.c`; TT swap tests and BO validation swapout/shrink paths cover backup integration indirectly. Debugfs and fault-injection paths need configuration-specific build/runtime coverage.
