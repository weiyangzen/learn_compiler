# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_sys_mgr.c

## Purpose
`xe_ttm_sys_mgr.c` implements the Xe TTM system-memory manager for `XE_PL_TT`. It provides lightweight allocation/free callbacks for TT-backed resources and registers them with the TTM device.

## Important APIs/Data Structures
Private `struct xe_ttm_sys_node` stores a `struct ttm_buffer_object *` and embeds `struct ttm_range_mgr_node`. The callback table `xe_ttm_sys_mgr_func` provides `.alloc`, `.free`, and `.debug`. The public entry point is `xe_ttm_sys_mgr_init()`.

## Control Flow
Allocation creates a flexible node with one range node, initializes the TTM resource, checks non-temporary allocations against manager usage, sets a synthetic range starting at zero, and marks `base.start` as `XE_BO_INVALID_OFFSET`. Free finalizes the TTM resource and releases the node. Init sizes the manager to total system RAM from `si_meminfo()`, sets `use_tt`, registers it as `XE_PL_TT`, marks it used, and adds a DRM-managed cleanup action. Cleanup disables use, evicts all resources, cleans up the manager, and unregisters it.

## Dependencies
The file depends on DRM managed actions, TTM placement/range/TT headers, system memory accounting, and `xe_bo.h` for `XE_BO_INVALID_OFFSET`.

## Integration Points
TTM uses this manager for system/TT placement allocations. Device teardown uses the DRM managed action to evict resources and detach the manager. Debugfs can call `.debug`, but this implementation intentionally avoids PM-sensitive inspection.

## Risks
The usage check compares `ttm_resource_manager_usage(man)` with `man->size << PAGE_SHIFT`, so any unit mismatch in TTM accounting would affect overcommit behavior. Cleanup returns early if eviction fails, leaving cleanup incomplete until managed action semantics handle reset/removal context. The debug callback is intentionally empty to avoid runtime PM hazards.

## Test/Build Signals
Build verifies TTM callback signatures. Runtime signals include successful `XE_PL_TT` manager registration, TT BO allocation/free success, and clean teardown without resource leaks or eviction errors.
