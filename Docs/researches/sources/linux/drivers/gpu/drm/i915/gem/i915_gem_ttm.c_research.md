# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm.c

## Purpose
This file implements the TTM-backed GEM object backend for i915. It bridges `drm_i915_gem_object` to embedded `ttm_buffer_object` state, creates and populates TTM translation tables, maps TTM resources to i915 scatter-gather tables, handles purge/shrink/truncate, implements CPU mmap fault handling, and registers the i915 TTM device callbacks.

## Important APIs/Data Structures
Important public/internal APIs include `i915_ttm_driver()`, `i915_ttm_sys_placement()`, `i915_ttm_resource_get_st()`, `i915_ttm_free_cached_io_rsgt()`, `i915_ttm_adjust_lru()`, `i915_ttm_purge()`, `i915_ttm_resource_mappable()`, `__i915_gem_ttm_object_init()`, and `i915_gem_ttm_system_setup()`. Key data structures are `struct i915_ttm_tt`, embedded `ttm_buffer_object`, `ttm_resource`, `ttm_placement`, object `ttm.cached_io_rsgt`, `ttm.get_io_page`, and `obj->mm.rsgt`.

## Control Flow
Object initialization sets up the GEM object, initializes TTM BO state as kernel or user type, installs an extra shrink pin, creates radix-tree state for I/O page lookup, initializes TTM with system placement, marks TTM creation complete, reattaches the region, adjusts domains/cache state, and unlocks the object.

Page acquisition builds placement from the object’s region and allowed placements, first validates against the preferred placement without eviction, then retries full placement with eviction, populates TTM TT pages if needed, obtains a refcounted scatter-gather table for the current TTM resource, installs common GEM pages, and adjusts LRU priority. The TTM TT path may use shmem-backed external pages for shrinkable cached system memory or the TTM pool for other memory.

Shrink/purge paths validate to empty placement or system placement, truncate shmem TT files for DONTNEED objects, clear GEM domains, free cached I/O SG tables, and mark objects purged. Mmap faults migrate nonmappable local-memory resources to CPU-accessible placements where possible, take runtime PM wakerefs for IOMEM CPU faults, delegate to TTM VM fault handling, and track local-memory userfaults.

## Dependencies
The file depends on DRM TTM core, shmem helpers from `i915_gem_shmem.c`, region/TTM buddy managers, i915 mmap/object/region helpers, TTM move/PM helpers, runtime PM, dma-resv fences, and memory-region-to-TTM type translation.

## Integration Points
This backend is registered as `i915_gem_ttm_obj_ops` and as TTM device callbacks. Memory-region setup uses `__i915_gem_ttm_object_init()` for TTM-backed regions. TTM move callbacks come from `i915_gem_ttm_move.c`, while PM backup state is freed via `i915_ttm_backup_free()`.

## Risks
Ghost TTM objects must not be downcast to i915 objects. The backend deliberately self-manages shrinker list membership outside the normal `mm.pages` lifecycle, so shrink pins and `ttm_shrinkable` must remain consistent. CPU mmap of nonmappable local memory can fail with SIGBUS. Cached SG tables must be invalidated on moves or delete notifications to prevent stale DMA addresses.

## Test/Build Signals
Build signals include TTM callback signatures and memory-region setup. Runtime signals include TTM object creation, local-memory migration/eviction, shrink/purge, mmap faults on mappable and nonmappable resources, swapped shmem TT recovery, and userfault autosuspend behavior.
