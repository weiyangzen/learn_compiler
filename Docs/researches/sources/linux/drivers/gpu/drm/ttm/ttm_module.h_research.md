# Research: sources/linux/drivers/gpu/drm/ttm/ttm_module.h

## Purpose
This private header exposes shared TTM module definitions used by implementation files, including the logging prefix, debugfs root, and system manager initialization prototype.

## Important APIs/Data Structures
It defines `TTM_PFX`, forward-declares `struct dentry` and `struct ttm_device`, declares `extern struct dentry *ttm_debugfs_root`, and declares `void ttm_sys_man_init(struct ttm_device *bdev)`.

## Control Flow
The header contains no executable control flow.

## Dependencies
Consumers rely on debugfs and TTM device definitions elsewhere. The system manager function is implemented outside this listed subset but is called from `ttm_device.c`.

## Integration Points
Included by core implementation files such as `ttm_device.c`, `ttm_bo.c`, `ttm_pool.c`, and `ttm_module.c`. It ties global debugfs state and system-manager initialization into the broader TTM module.

## Risks
The header's shared global debugfs declaration means initialization ordering matters. Any signature change to `ttm_sys_man_init()` affects device initialization.

## Test/Build Signals
Build failures here affect most TTM implementation files. `ttm_device_test.c` indirectly validates that `ttm_sys_man_init()` installs a usable system manager.
