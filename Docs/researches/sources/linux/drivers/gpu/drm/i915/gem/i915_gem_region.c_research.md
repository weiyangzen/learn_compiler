# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_region.c

## Purpose
This file provides common GEM object creation and iteration logic for `intel_memory_region` backends. It attaches objects to region lists, creates objects through region-specific `init_object` callbacks, validates placement constraints, and supplies a generic region-object processing loop used by PM and migration-style operations.

## Important APIs/Data Structures
Core functions are `i915_gem_object_init_memory_region()`, `i915_gem_object_release_memory_region()`, `i915_gem_object_create_region()`, `i915_gem_object_create_region_at()`, and `i915_gem_process_region()`. The important data structures are `intel_memory_region`, `drm_i915_gem_object`, `mm.region`, `mm.region_link`, and `i915_gem_apply_to_region`.

## Control Flow
Creation validates allocation flags, memory-region presence, page-size constraints, total size, and contiguous requirements. It rounds the object size to the requested/default page size, allocates a GEM object, adjusts PM flags for sub-min-page-size objects, and then calls `mem->ops->init_object()`. Region-at creation additionally validates fixed offset/size alignment and visible aperture constraints.

`i915_gem_process_region()` locks the region object list, temporarily moves each object to a side list, takes a ref if possible, drops the region lock, locks the object with a wound/wait context, calls the supplied operation only if the object still belongs to the region, then restores list membership at the end.

## Dependencies
The file depends on `intel_memory_region` operations, GEM object allocation/free/locking, i915 tracing, GGTT aperture checks, and UAPI allocation flags.

## Integration Points
All memory-region-backed object factories use this code, including shmem, stolen memory, and TTM system/local-memory backends. TTM PM uses `i915_gem_process_region()` to back up, restore, and recover all objects in a local-memory region.

## Risks
Region iteration intentionally removes objects while walking; concurrent iterators may not observe every object. The object’s region can change after a ref is taken and before object lock, so the code rechecks `obj->mm.region`. Incorrect flag combinations, fixed offsets, or page sizes can produce invalid GTT placements or PM backup gaps.

## Test/Build Signals
Object creation across all memory-region backends exercises this file. Fixed-offset stolen/preallocated objects and TTM PM region walks are important runtime signals. `GEM_BUG_ON` checks catch invalid page-size and alignment assumptions.
