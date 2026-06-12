# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm.h

## Purpose
This header defines the i915 TTM backend interface, including conversions between GEM objects and embedded TTM buffer objects, memory type constants, placement helpers, resource scatter-gather access, purge/LRU helpers, and CPU/GTT resource classification.

## Important APIs/Data Structures
Important inline APIs are `i915_gem_to_ttm()`, `i915_ttm_is_ghost_object()`, `i915_ttm_to_gem()`, `i915_ttm_gtt_binds_lmem()`, and `i915_ttm_cpu_maps_iomem()`. It declares `i915_ttm_bo_destroy()`, `__i915_gem_ttm_object_init()`, `i915_ttm_sys_placement()`, `i915_ttm_free_cached_io_rsgt()`, `i915_ttm_resource_get_st()`, `i915_ttm_adjust_lru()`, `i915_ttm_purge()`, and `i915_ttm_resource_mappable()`.

## Control Flow
The header has inline classification and conversion logic. TTM memory type constants map i915 concepts onto TTM placements: local memory starts at `TTM_PL_PRIV`, system uses `TTM_PL_SYSTEM`, stolen uses `TTM_PL_VRAM`, and GGTT uses `TTM_PL_TT`.

## Dependencies
It includes TTM placement definitions and i915 GEM object type definitions. Most heavy behavior is implemented in `i915_gem_ttm.c` and movement helpers.

## Integration Points
TTM-backed memory regions call `__i915_gem_ttm_object_init()`. Move, PM, mmap, and shrink code use the conversion and resource helpers. The ghost-object check is required by TTM callbacks that may receive non-i915 ghost BOs.

## Risks
The conversion helpers assume the TTM BO is embedded at the expected object member; using them on ghost objects is unsafe. Resource classification drives cache mapping, GTT binding, and CPU accessibility, so wrong mem_type handling can corrupt mapping behavior.

## Test/Build Signals
Compilation of TTM backend, move, and PM files validates this header. Runtime validation comes from migration between system, local, stolen, and evicted resources.
