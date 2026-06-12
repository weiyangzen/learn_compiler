# Research: sources/linux/include/drm/ttm/ttm_resource.h

## Purpose
Defines TTM resource managers, resources, LRU items, bulk moves, cursors, bus placement, and kmap iterator specializations for memory resources.

## Important APIs/Data Structures
Important structures include `ttm_lru_item`, `ttm_resource_manager_func`, `ttm_resource_manager`, `ttm_bus_placement`, `ttm_resource`, `ttm_lru_bulk_move`, `ttm_resource_cursor`, `ttm_kmap_iter_iomap`, and `ttm_kmap_iter_linear_io`. APIs initialize/free resources, move them on LRUs, walk managers, report usage, and create kmap iterators.

## Control Flow
Resource managers allocate a `ttm_resource` for a BO placement, attach it to LRU lists, expose bus/IO mapping information, participate in eviction walks and bulk tail moves, then free the resource through the manager callback.

## Dependencies
Depends on Linux list/mutex/iosys-map/dma-fence types, TTM caching and kmap iterator headers, and forward declarations for DRM printing, io mappings, scatter-gather, cgroup, and BO types.

## Integration Points
This is the core link between BO placement requests and concrete memory manager implementations such as the range manager.

## Risks
LRU state is protected by device locks, while manager internals need their own locking. Incorrect `intersects`/`compatible` callbacks can cause bad eviction choices or unnecessary moves.

## Test/Build Signals
Build signals are manager callback compatibility. Runtime signals include accurate memory usage, correct LRU ordering, successful manager iteration, and balanced resource alloc/free.
