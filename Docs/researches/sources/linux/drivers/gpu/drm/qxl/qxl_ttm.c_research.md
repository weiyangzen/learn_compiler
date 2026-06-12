# Research: sources/linux/drivers/gpu/drm/qxl/qxl_ttm.c

## Purpose
This file connects QXL BOs to the DRM TTM memory manager. It defines placement eviction policy, I/O memory reservation, TTM TT creation/destruction, BO move behavior, memory type initialization, teardown, and debugfs exposure.

## Important APIs/data structures
- `qxl_bo_driver` is the `ttm_device_funcs` table.
- `qxl_ttm_io_mem_reserve()` maps TTM memory types to system memory, VRAM BAR offsets, or surface RAM BAR offsets.
- `qxl_evict_flags()` moves evicted objects to CPU/system placement.
- `qxl_bo_move_notify()` evicts host surface state when a surface BO leaves private memory.
- `qxl_bo_move()` handles null moves, multihop through system memory, wait, and memcpy moves.
- `qxl_ttm_init()` initializes TTM, VRAM range manager, and private surface range manager.

## Control flow
Initialization creates the TTM device using the DRM anonymous inode mapping and vma offset manager, initializes VRAM size from the RAM header offset, initializes surface memory from the PCI surface BAR, and logs memory sizes. Move paths notify surface state, wait for BO idle, and perform null or memcpy moves. Finalization tears down range managers and the TTM device.

## Dependencies
The file depends on DRM TTM core, TTM range managers, DRM debugfs, QXL device memory sizes, BO type detection, placement helpers, and surface eviction.

## Integration points
`qxl_object.c` calls `qxl_ttm_init()` and `qxl_ttm_fini()` through BO init/fini wrappers. Debugfs initialization in `qxl_debugfs.c` calls `qxl_ttm_debugfs_init()`.

## Risks
Surface BO moves must evict host surfaces to prevent stale host references. Initial placement of non-system BOs without old memory may require `-EMULTIHOP`. Incorrect BAR size or RAM header offsets can mis-size VRAM and corrupt allocation policy.

## Test/build signals
Expected logs report VRAM, I/O pages, and surface memory. TTM debugfs should expose `qxl_mem_mm` and `qxl_surf_mem_mm` when debugfs is enabled. Eviction during suspend should complete without pinned or stale-surface failures.
