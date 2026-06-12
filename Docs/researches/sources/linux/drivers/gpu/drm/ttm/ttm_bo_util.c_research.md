# Research: sources/linux/drivers/gpu/drm/ttm/ttm_bo_util.c

## Purpose
This file provides BO utility operations: IO memory reservation/free, memcpy moves, kernel mappings, accelerated move cleanup, ghost transfer objects, resource assignment after moves, LRU walking, and BO shrinking.

## Important APIs/Data Structures
Exports include `ttm_mem_io_reserve()`, `ttm_mem_io_free()`, `ttm_move_memcpy()`, `ttm_bo_move_memcpy()`, `ttm_io_prot()`, `ttm_bo_kmap_try_from_panic()`, `ttm_bo_kmap()`, `ttm_bo_kunmap()`, `ttm_bo_vmap()`, `ttm_bo_vunmap()`, `ttm_bo_move_accel_cleanup()`, `ttm_bo_move_sync_cleanup()`, `ttm_bo_pipeline_gutting()`, `ttm_lru_walk_for_evict()`, `ttm_bo_lru_cursor_init()`, `ttm_bo_lru_cursor_first()`, `ttm_bo_lru_cursor_next()`, `ttm_bo_lru_cursor_fini()`, `ttm_bo_shrink()`, `ttm_bo_shrink_suitable()`, and `ttm_bo_shrink_avoid_wait()`. Internal `struct ttm_transfer_obj` wraps a ghost BO for old placement.

## Control Flow
Move helpers reserve IO mappings or TT maps, copy or clear page-by-page, and then clean up by either waiting synchronously or creating ghost transfer BOs for fenced asynchronous moves. Mapping helpers select kmap, vmap, ioremap, or premapped bus addresses based on resource bus properties and TT caching. `ttm_bo_pipeline_gutting()` frees or ghosts current contents, leaving an unpopulated system TT. LRU walkers iterate manager resources while handling trylock, WW ticket locking, reference acquisition, resource movement races, and cursor cleanup. Shrink helpers optionally move to system, wait for idle, and back up or purge TT contents.

## Dependencies
The file depends on DRM cache/copy helpers, Linux kmap/vmap/ioremap APIs, DMA fences/reservations, TTM TT/pool/backup paths, TTM resource managers, and driver IO memory callbacks.

## Integration Points
`ttm_bo.c` relies on this file for move cleanup, resource gutting, and LRU walks. VM fault and access code uses mapping helpers. Driver move callbacks often call `ttm_bo_move_memcpy()` or accelerated cleanup helpers.

## Risks
Ghost BO transfer is delicate because it copies BO state and then repairs members that cannot be copied directly. Mapping paths must pair IO reservation with free and choose correct cache protections. LRU walking is lock-order sensitive and converts some WW deadlocks to allocation retry signals.

## Test/Build Signals
Indirect coverage comes from BO validation tests for multihop, eviction, gutting, fence waits, and swapout. Mapping helpers are less directly covered in this subset and rely on build and driver integration.
