# Research: sources/linux/drivers/gpu/drm/vc4/vc4_debugfs.c

## Purpose

`vc4_debugfs.c` centralizes VC4 debugfs registration. It attaches global driver debugfs files during DRM minor registration and provides a small helper for exposing MMIO register sets through `drm_print_regset32()`.

## Important APIs and Data Structures

- `vc4_debugfs_init(struct drm_minor *minor)` is the DRM driver's `debugfs_init` callback.
- `vc4_debugfs_add_regset32(struct drm_device *drm, const char *name, struct debugfs_regset32 *regset)` registers a named debugfs file that prints a supplied `debugfs_regset32`.
- `vc4_debugfs_regset32()` is the seq-file show callback used by `drm_debugfs_add_file()`.
- The callback expects `struct drm_debugfs_entry` in `seq_file.private` and the regset in `entry->file.data`.

## Control Flow

When the DRM device registers minors, `vc4_debugfs_init()` gets the private `vc4_dev`, always initializes HVS debugfs, and, if V3D exists, also initializes BO-cache and V3D debugfs files. Each registration is wrapped in `drm_WARN_ON()` so initialization failures are visible but do not change the callback signature.

For register dumps, subsystem files call `vc4_debugfs_add_regset32()` with their regset. Opening the generated debugfs file runs `vc4_debugfs_regset32()`, which enters the DRM device with `drm_dev_enter()`, prints the register set through a seq-file DRM printer, exits with `drm_dev_exit()`, and returns `-ENODEV` if the device is unplugged.

## Dependencies

The file depends on DRM debugfs infrastructure, DRM printers, Linux seq-file/debugfs APIs, and shared VC4 declarations in `vc4_drv.h`. It calls debugfs initializers implemented outside this source file: `vc4_hvs_debugfs_init()`, `vc4_bo_debugfs_init()`, and `vc4_v3d_debugfs_init()`.

## Integration Points

- `vc4_drv.c` assigns `vc4_debugfs_init` as the `debugfs_init` callback for both VC4 and VC5 DRM driver structures when `CONFIG_DEBUG_FS` is enabled.
- Display and encoder files such as CRTC, DPI, and DSI use `vc4_debugfs_add_regset32()` from late-register callbacks to expose their MMIO register snapshots.
- `vc4_drv.h` provides an empty inline stub for `vc4_debugfs_add_regset32()` when debugfs is disabled, letting call sites compile without local `#ifdef`s.

## Risks

The helper reads live device registers, so `drm_dev_enter()` is essential for unplug/shutdown safety. Debugfs initialization is intentionally best-effort; failures are warned rather than propagated, so missing debug files can be overlooked unless logs are checked. Register-set callers must ensure their `debugfs_regset32` storage lives at least as long as the DRM device registration.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_DEBUG_FS`. Runtime signals include visible debugfs files for HVS and, when V3D is present, BO/V3D state; CRTC/DPI/DSI register files should print via `drm_print_regset32()` without device-enter failures on a live device.
