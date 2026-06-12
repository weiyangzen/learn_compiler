# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_mock_manager.c

## Purpose
This file implements mock TTM resource managers for KUnit tests. It provides a GPU-buddy-backed manager for realistic allocation/free behavior and two negative managers that always return `-ENOSPC` or `-EBUSY`.

## Important APIs/Data Structures
Exports include `ttm_mock_manager_init()`, `ttm_mock_manager_fini()`, `ttm_bad_manager_init()`, `ttm_busy_manager_init()`, and `ttm_bad_manager_fini()`. Internal callbacks include `ttm_mock_manager_alloc()`, `ttm_mock_manager_free()`, `ttm_bad_manager_alloc()`, `ttm_busy_manager_alloc()`, `ttm_bad_manager_free()`, and `ttm_bad_manager_compatible()`. Core structures are `struct ttm_mock_manager`, `struct ttm_mock_resource`, `struct ttm_resource_manager`, and `struct gpu_buddy`.

## Control Flow
The good manager allocates a `ttm_mock_resource`, initializes it with `ttm_resource_init()`, translates placement flags into GPU buddy allocation flags, then allocates blocks under a mutex. Freeing releases buddy blocks, finalizes the TTM resource, and frees the wrapper. Initialization creates the manager, initializes GPU buddy, marks `use_tt`, installs the manager in the target memory type, and marks it used. Finalization evicts all BOs, disables the manager, tears down GPU buddy, and clears the driver slot. Bad and busy managers install simple callbacks that fail allocation but claim compatibility.

## Dependencies
The implementation depends on Linux `gpu_buddy`, TTM resource/device/placement APIs, KUnit test memory types from the header, and kernel export/module infrastructure.

## Integration Points
`ttm_bo_validate_test.c` uses these managers to model VRAM, TT, failing desired domains, busy fallback domains, capacity pressure, and eviction behavior. They plug into `ttm_set_driver_manager()` so production BO/resource code sees normal manager callbacks.

## Risks
`ttm_mock_manager_fini()` returns early if eviction fails, which can leave a manager installed during a failed test path. The bad manager's no-op free and always-compatible callback are intentionally unrealistic and should remain confined to tests.

## Test/Build Signals
Exported GPL helper symbols must resolve for TTM KUnit test modules. Allocation and eviction test failures often trace back to this file's manager capacity or callback semantics.
