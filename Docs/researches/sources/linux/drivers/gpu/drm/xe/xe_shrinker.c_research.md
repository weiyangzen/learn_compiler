# Research: sources/linux/drivers/gpu/drm/xe/xe_shrinker.c

## Purpose
Implements a per-device memory shrinker for Xe BOs, tracking shrinkable/purgeable pages and reclaiming TTM-backed objects under memory pressure.

## Important APIs/Data Structures
- `struct xe_shrinker` stores device pointer, accounting lock, page counters, Linux shrinker pointer, and runtime PM worker.
- `xe_shrinker_mod_pages()` updates shrinkable/purgeable accounting.
- `xe_shrinker_create()` allocates, registers, and manages cleanup of the shrinker.
- `xe_shrinker_count()` and `xe_shrinker_scan()` are Linux shrinker callbacks.

## Control Flow
The count callback reports purgeable pages plus shrinkable pages only when backup storage can be used. The scan callback first tries purge/writeback-light reclaim, then escalates to non-idle and writeback-capable shrinking depending on `gfp_mask` and `ttm_bo_shrink_avoid_wait()`. Runtime PM is acquired only when flat CCS/system backup may require an active device; if reclaim context cannot safely wake the device, a worker performs a wake outside reclaim.

## Dependencies
Depends on Linux shrinker APIs, DRM managed cleanup, TTM backup/BO/resource manager APIs, Xe BO shrink helpers, and runtime PM helpers.

## Integration Points
Registered during device memory initialization and used by BO accounting paths through `xe_shrinker_mod_pages()`.

## Risks
Reclaim context constraints are subtle: blocking GPU waits, writeback, and runtime PM wakeups must respect `gfp_mask` and shrinker safety. Cleanup asserts that accounting returns to zero. Trylock-only LRU walking can skip objects under pressure.

## Test/Build Signals
Build requires kernel shrinker and TTM shrink support. Runtime signals include page accounting changes, memory pressure invoking scan/count callbacks, and successful purge/writeback without reclaim deadlocks.
