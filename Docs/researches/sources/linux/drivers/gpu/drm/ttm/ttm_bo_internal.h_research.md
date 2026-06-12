# Research: sources/linux/drivers/gpu/drm/ttm/ttm_bo_internal.h

## Purpose
This internal header provides reference-count helpers for `struct ttm_buffer_object` and declares the internal `ttm_bo_put()` release entry point.

## Important APIs/Data Structures
It defines inline `ttm_bo_get()` and `ttm_bo_get_unless_zero()`, both operating on `bo->kref`, and declares `void ttm_bo_put(struct ttm_buffer_object *bo)`.

## Control Flow
`ttm_bo_get()` unconditionally increments the BO kref. `ttm_bo_get_unless_zero()` attempts to increment only if the kref is nonzero and returns the BO pointer on success or NULL on failure. This is used in lookup and LRU-walk contexts where objects may be concurrently destroyed.

## Dependencies
The header includes `<drm/ttm/ttm_bo.h>` for the BO definition and relies on Linux kref helpers.

## Integration Points
`ttm_bo.c`, `ttm_bo_util.c`, and `ttm_device.c` use these helpers when walking LRUs, resurrecting delayed deletes, and holding references across dropped locks.

## Risks
Misuse of `ttm_bo_get_unless_zero()` can either resurrect dead objects or fail to protect objects after dropping `lru_lock`. The header intentionally stays small because BO release semantics live in `ttm_bo.c`.

## Test/Build Signals
No standalone tests target this header, but LRU, eviction, deletion, and device DMA-clear tests depend on correct reference behavior.
