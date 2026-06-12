# Research: sources/linux/drivers/accel/qaic/qaic_debugfs.h

## Purpose
Defines the public debugfs-facing QAIC helper API and hides it behind `CONFIG_DEBUG_FS` so the main driver can call debugfs hooks unconditionally.

## Important APIs/Data Structures
Exports `qaic_bootlog_register()`, `qaic_bootlog_unregister()`, and `qaic_debugfs_init(struct qaic_drm_device *qddev)`. Under `!CONFIG_DEBUG_FS`, it replaces them with zero-cost inline stubs.

## Control Flow
There is no runtime logic in this header. The preprocessor chooses between real declarations and no-op inlines during compilation.

## Dependencies
Includes `drm/drm_file.h` to satisfy the forward use of `struct qaic_drm_device` from the implementation side and relies on the kernel config symbol `CONFIG_DEBUG_FS`.

## Integration Points
Included by `qaic_drv.c` and `qaic_debugfs.c`. It lets `qaic_drv.c` invoke bootlog registration and per-device debugfs initialization without local `#ifdef` blocks.

## Risks
The main risk is interface drift: if the implementation signature changes and the stub declarations do not match, non-debug builds can break differently from debug builds.

## Test/Build Signals
Build signal is binary: with `CONFIG_DEBUG_FS=y`, `qaic_debugfs.c` supplies the functions; otherwise the inline stubs are used and no debugfs objects should appear at runtime.
