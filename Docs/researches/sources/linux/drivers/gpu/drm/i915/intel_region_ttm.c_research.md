# Research: sources/linux/drivers/gpu/drm/i915/intel_region_ttm.c

## Purpose
This file connects i915 memory regions to the DRM TTM memory manager. It initializes the per-device TTM device, maps i915 region types to TTM memory types, creates/finalizes buddy managers for regions, converts TTM resources to refcounted sg tables, and provides selftest-only standalone resource allocation.

## Important APIs/Data Structures
- Device lifecycle: `intel_region_ttm_device_init()` and `intel_region_ttm_device_fini()`.
- Type mapping: `intel_region_to_ttm_type()`.
- Region lifecycle: `intel_region_ttm_init()` and `intel_region_ttm_fini()`.
- Resource conversion: `intel_region_ttm_resource_to_rsgt()`.
- Resource freeing: `intel_region_ttm_resource_free()`.
- Selftest-only allocation: `intel_region_ttm_resource_alloc()`.

## Control Flow
The driver initializes the TTM device with the i915 TTM driver callbacks and DRM mapping state. Each eligible memory region initializes a TTM buddy manager sized to the region and I/O aperture, then stores the manager in `mem->region_private`. Finalization first cleans up move fences, repeatedly flushes free objects and drains the TTM workqueue until the region object list empties, then finalizes the buddy manager. Resource conversion chooses range-manager or buddy-resource sg-table construction based on `mem->is_range_manager`.

## Dependencies
- DRM TTM device, range manager, resource manager, place, and buffer object APIs.
- `i915_ttm_buddy_manager` for manager creation/finalization and sg-table conversion.
- GEM region and TTM object helpers.
- `intel_memory_region` state and type values.
- Selftest configuration controls standalone allocation support.

## Integration Points
- `intel_memory_region_create()` invokes region ops that can call these TTM helpers.
- GEM TTM backends use resource-to-rsgt conversion for DMA/GTT mapping.
- Local-memory availability and reservation code depend on the manager installed in `region_private`.
- Device-level TTM setup must precede per-region initialization.

## Risks
- TTM memory type calculation uses driver-private slots for local/mock regions; instances must not exceed `TTM_NUM_MEM_TYPES`.
- Region teardown intentionally refuses to free if objects leak, avoiding use-after-free at the cost of retained resources.
- Selftest allocation bypasses normal TTM eviction and must remain limited to callers that understand that constraint.
- Visible aperture handling changes allocation placement for GPU-only versus CPU-visible objects.

## Test/Build Signals
- `GEM_BUG_ON` checks validate supported region types and TTM type bounds.
- Teardown loops, object-list checks, and `GEM_WARN_ON` expose leaks or manager finalization failures.
- Selftest-only APIs are compiled under `CONFIG_DRM_I915_SELFTEST`.
