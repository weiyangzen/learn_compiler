# Research: sources/linux/drivers/gpu/drm/ttm/ttm_sys_manager.c

## Purpose
Defines the simple TTM system-memory resource manager used for resources without an explicit address range allocation.

## Important APIs and Data Structures
`ttm_sys_man_alloc()` allocates a plain `struct ttm_resource`; `ttm_sys_man_free()` finalizes and frees it. `ttm_sys_manager_func` supplies the callback table. `ttm_sys_man_init()` initializes `bdev->sysman`, sets the callback table, and marks it used.

## Control Flow
Allocation creates a zeroed resource, initializes it with the requested BO and placement, and returns it. Freeing finalizes through common TTM resource cleanup and releases memory. Initialization wires the system manager into the TTM device with the device's `no_alloc_resource` flag and size zero.

## Dependencies
Depends on TTM resource/device/placement headers and Linux slab allocation. It includes `ttm_module.h` for local TTM module context.

## Integration Points
This file is the system-memory counterpart to range managers. It relies on `ttm_resource.c` for initialization, finalization, and manager state transitions.

## Risks
Because no physical range is allocated, callers must not assume a meaningful `start` address. Allocation failures only return `-ENOMEM`; higher layers need fallback paths.

## Test and Build Signals
Build requires core TTM objects. Tests should cover BO placement in system memory, allocation/free unwind paths, and interaction with `no_alloc_resource` configurations.
