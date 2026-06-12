# Research: sources/linux/drivers/gpu/drm/ttm/ttm_range_manager.c

## Purpose
Provides the generic TTM range resource manager backed by `drm_mm`. It allocates page-frame ranges for a selected TTM memory type, tracks them as `ttm_range_mgr_node`, and installs/removes the manager in a `ttm_device` slot.

## Important APIs and Data Structures
`struct ttm_range_manager` embeds `struct ttm_resource_manager`, a `struct drm_mm`, and a spinlock. Main exported APIs are `ttm_range_man_init_nocheck()` and `ttm_range_man_fini_nocheck()`. The manager function table supplies `alloc`, `free`, `intersects`, `compatible`, and `debug` callbacks. Allocations use `struct ttm_range_mgr_node` and `drm_mm_node`.

## Control Flow
Initialization allocates the manager, sets `use_tt` and the function table, initializes TTM accounting and `drm_mm`, registers it with `ttm_set_driver_manager()`, and marks it used. Allocation creates a node, initializes the base resource, chooses best-fit or high/top-down insertion, inserts within `fpfn`/`lpfn`, and records the start page. Free removes the `drm_mm_node`, finalizes the resource, and frees memory. Finalization marks the manager unused, evicts all resources, tears down `drm_mm`, cleans up the resource manager, clears the device slot, and frees the wrapper.

## Dependencies
Depends on TTM device/resource/placement/BO APIs, `drm_mm`, allocation helpers, exports, and spinlocks.

## Integration Points
Used by TTM memory types that need address-range allocation. `ttm_resource.c` supplies common resource lifecycle and eviction helpers used here.

## Risks
Fragmentation can make spinlocked `drm_mm` operations expensive. Finalization returns early if eviction fails, leaving teardown incomplete. Placement bounds and page rounding must match callers' size and alignment assumptions.

## Test and Build Signals
Build requires DRM TTM headers and `drm_mm`. Useful signals are successful TTM selftests or driver tests that allocate, evict, debug-print, and finalize range-managed memory.
