# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_system_manager.c

## Purpose
This file implements the vmwgfx TTM resource manager for the driver's private system placement type `VMW_PL_SYSTEM`. It allocates plain `ttm_resource` objects for system-memory placements and registers the manager with the device.

## Important APIs/data structures
`vmw_sys_manager_func` provides `.alloc` and `.free` callbacks. `vmw_sys_man_init()` allocates and initializes a `ttm_resource_manager`, marks it as TT-backed, registers it as `VMW_PL_SYSTEM`, and enables it. `vmw_sys_man_fini()` evicts all resources, disables and cleans the manager, unregisters it, and frees it.

## Control flow
Allocation zeroes a `ttm_resource`, then initializes it with `ttm_resource_init()`. Freeing finalizes the resource and releases memory. Driver initialization calls `vmw_sys_man_init()` after the TTM device is ready. Driver teardown calls `vmw_sys_man_fini()` before destroying the TTM device.

## Dependencies
The file depends on `vmwgfx_drv.h`, TTM device/resource/placement APIs, `VMW_PL_SYSTEM`, and kernel slab allocation helpers.

## Integration points
The manager is used by vmwgfx BO validation and movement when a buffer is placed in the driver's system-memory domain rather than core `TTM_PL_SYSTEM`. `vmwgfx_ttm_buffer.c` recognizes both `TTM_PL_SYSTEM` and `VMW_PL_SYSTEM` as system-like placements.

## Risks
Teardown must evict all managed resources before unregistering and freeing the manager. Since `man->use_tt = true`, move/bind paths treat this placement as TT-backed; mismatches with move logic can cause unnecessary bind/unbind operations.

## Test/build signals
Build coverage is vmwgfx with TTM enabled. Runtime signals include successful driver load/unload, BO validation into `VMW_PL_SYSTEM`, eviction during unload, and absence of TTM manager leaks or use-after-free warnings.
