# Research: sources/linux/drivers/gpu/drm/ttm/ttm_resource.c

## Purpose
Implements common TTM resource lifecycle, LRU handling, bulk movement, manager accounting, eviction traversal, debugfs exposure, and kmap iterator helpers used by TTM-backed DRM drivers.

## Important APIs and Data Structures
Public APIs include `ttm_resource_init()`, `ttm_resource_fini()`, `ttm_resource_alloc()`, `ttm_resource_free()`, `ttm_resource_intersects()`, `ttm_resource_compatible()`, `ttm_resource_set_bo()`, manager init/debug/usage/evict helpers, cursor iteration, and kmap iterator initializers. Key structures are `ttm_resource`, `ttm_resource_manager`, `ttm_lru_bulk_move`, `ttm_resource_cursor`, `ttm_kmap_iter`, and `ttm_buffer_object`.

## Control Flow
Resource allocation delegates to the memory manager callback, then charges cgroup device memory when appropriate and binds the resource to a BO. Freeing uncharges, clears bulk-move state, calls manager free, and nulls the pointer. LRU operations move individual resources or bulk ranges while adjusting active cursors. Manager eviction walks resources through cursor helpers and calls `ttm_bo_evict()` until the manager is empty or an error occurs. Kmap iterators map either IO memory or linear IO ranges page by page.

## Dependencies
Depends on Linux debugfs, scatterlist, cgroup device memory, IO mapping, DRM print/util helpers, and TTM BO/placement/TT APIs.

## Integration Points
`ttm_range_manager.c`, `ttm_sys_manager.c`, and TTM drivers rely on these common manager callbacks and accounting functions. Debugfs entries expose manager state through `ttm_resource_manager_create_debugfs()`.

## Risks
LRU and cursor correctness are concurrency-sensitive under `lru_lock`. Cgroup charge failures must unwind allocations correctly. Eviction behavior depends on manager callback accuracy for intersection and compatibility checks.

## Test and Build Signals
Signals include TTM tests for allocation/free, cgroup accounting, swap/eviction, bulk LRU movement, debugfs show paths, and kmap iterator mapping over IO resources.
