# Research: sources/linux/include/drm/drm_drv.h

## Purpose
`drm_drv.h` defines the DRM driver feature flags, `struct drm_driver` callback table, device allocation/registration lifetime APIs, device unplug/wedged reporting APIs, feature-check helpers, and debugfs root hooks.

## Important APIs/Data Structures
`enum drm_driver_feature` includes modern features such as `DRIVER_GEM`, `DRIVER_MODESET`, `DRIVER_RENDER`, `DRIVER_ATOMIC`, syncobj support, compute accel, GPUVA, and cursor hotspot support, plus legacy AGP/DMA/IRQ flags. `struct drm_driver` provides open/postclose, deprecated load/unload/release, master hooks, `debugfs_init`, GEM creation/import callbacks, PRIME handle callbacks, dumb-buffer callbacks, `fbdev_probe`, fdinfo printing, version strings, feature mask, private IOCTL table, and file operations. APIs include `devm_drm_dev_alloc()`, `drm_dev_alloc()`, `drm_dev_register()`, `drm_dev_unregister()`, refcount get/put, `drm_dev_enter()`, `drm_dev_exit()`, `drm_dev_unplug()`, `drm_dev_wedged_event()`, and feature-check helpers.

## Control Flow
Drivers allocate a device, initialize mode/GEM/driver state, then call `drm_dev_register()` last to expose userspace access. Opened files flow through driver `open` and `postclose`. Dumb buffers and PRIME imports route through callbacks or helper defaults. Device removal calls unregister and drops references. Hot-unplug-sensitive paths wrap hardware access in `drm_dev_enter()`/`drm_dev_exit()`.

## Dependencies
The header includes list, irqreturn, `video/nomodeset.h`, and `drm_device.h`. It forward-declares framebuffer helper, files, GEM objects, master/minor, dma-buf, display mode, dumb-create args, printer, sg table, and memory cgroup region types.

## Integration Points
This is the driver binding contract for DRM core, KMS mode config, GEM memory managers, fbdev emulation, PRIME, fdinfo accounting, private IOCTLs, debugfs, and character-device file operations.

## Risks
Deprecated load/unload/release hooks can race with userspace if used in new drivers. Feature flags must be accurate because core behavior and debugfs entries are gated on them. `DRIVER_COMPUTE_ACCEL` is mutually exclusive with render/modeset. `drm_dev_is_unplugged()` is documented as racy compared with enter/exit.

## Test/Build Signals
Build checks catch callback signature mismatches and feature enum usage. Runtime tests include register/unregister order, open/postclose resource cleanup, dumb-buffer creation/mapping, PRIME import/export, fdinfo output, debugfs registration, hot-unplug paths, and nomodeset/firmware-only gating.
