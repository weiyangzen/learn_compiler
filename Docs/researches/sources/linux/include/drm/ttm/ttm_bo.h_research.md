# Research: sources/linux/include/drm/ttm/ttm_bo.h

## Purpose
Defines the core TTM buffer object API: object type, placement state, reservation context, LRU walk support, kernel mapping helpers, pinning, mmap/fault support, and cleanup primitives.

## Important APIs/Data Structures
Key structures include `enum ttm_bo_type`, `struct ttm_buffer_object`, `ttm_bo_kmap_obj`, `ttm_operation_ctx`, `ttm_lru_walk_ops`, `ttm_lru_walk_arg`, `ttm_lru_walk`, shrink flags, and LRU cursor helpers. APIs cover BO init/fini, LRU moves, kmap/vmap, mmap/fault, pin/unpin, validation/gutting, TT destruction, and LRU iteration.

## Control Flow
Typical flow creates a BO, assigns TT/resource placement, reserves it for validation, moves or evicts it through TTM, maps it for CPU access when needed, pins while scanout or GPU use requires stable placement, then releases/finalizes when references drop.

## Dependencies
Depends on DRM GEM, Linux kref/list/work structures, DMA reservation concepts, TTM device/resource/placement/TT declarations, iosys maps, and VM fault types.

## Integration Points
This is the central integration point for DRM drivers using TTM. Driver-specific BO subclasses embed or derive from `ttm_buffer_object` while TTM core manages resource placement, CPU mapping, and LRU/eviction behavior.

## Risks
Most mutable fields require the BO reservation lock. Pin counts, delayed delete, external scatter-gather state, and LRU state are lifetime-sensitive; wrong locking can corrupt eviction or mapping paths.

## Test/Build Signals
Build signals are broad because many TTM drivers include this header. Runtime signals include successful BO validation/migration, correct mmap faults, stable pin/unpin counts, and no LRU corruption under eviction.
