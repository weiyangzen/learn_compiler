# Research: sources/linux/drivers/gpu/drm/qxl/qxl_debugfs.c

## Purpose
This file exposes QXL diagnostic state through DRM debugfs when `CONFIG_DEBUG_FS` is enabled.

## Important APIs/data structures
- `qxl_debugfs_irq_received()` prints aggregate and per-interrupt counters.
- `qxl_debugfs_buffers_info()` walks `qdev->gem.objects` and counts bookkeeping fences for each buffer.
- `qxl_debugfs_list` registers `irq_received` and `qxl_buffers`.
- `qxl_debugfs_add_files()` lets other QXL components register additional debugfs file lists while avoiding duplicate registration.

## Control flow
At debugfs initialization, the file creates the built-in QXL entries and initializes TTM debugfs. Additional file lists are tracked in `qdev->debugfs`; duplicates are ignored, and exceeding `QXL_DEBUGFS_MAX_COMPONENTS` logs errors.

## Dependencies
The file depends on DRM debugfs helpers, DRM info nodes, QXL GEM object lists, DMA reservation iterators, and TTM debugfs initialization declared in `qxl_drv.h`.

## Integration points
`qxl_drv.c` wires `qxl_debugfs_init` into the `drm_driver`. TTM integration is delegated to `qxl_ttm_debugfs_init()`. The buffer report observes objects created by `qxl_gem.c` and `qxl_object.c`.

## Risks
Debugfs code reads the GEM object list without taking `qdev->gem.mutex`, so it is diagnostic rather than a synchronization boundary. `qxl_debugfs_add_files()` assumes `qdev->ddev.primary` and its debugfs root are valid when debugfs is enabled.

## Test/build signals
With debugfs enabled, expected files are `irq_received`, `qxl_buffers`, and TTM memory manager entries. With debugfs disabled, the functions compile to minimal stubs and should not create files.
