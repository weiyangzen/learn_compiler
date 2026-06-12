# Research: sources/linux/drivers/gpu/drm/armada/armada_drv.c

## Purpose
Implements the top-level Armada DRM platform driver and component master. It registers GEM ioctls, DRM driver operations, mode config, linear memory management, component binding, vblank, polling, debugfs, client setup, and module init/exit.

## Important APIs/Data Structures
- `armada_ioctls[]` exposes private GEM create, mmap, and pwrite ioctls.
- `armada_drm_driver` defines GEM import, dumb create, fbdev ops, driver features, fops, and ioctl table.
- `armada_drm_bind()` allocates `struct armada_private`, initializes KMS state, binds LCD components, and registers DRM.
- `armada_drm_probe()` handles OF component probing and legacy platform-data matching.
- `armada_drm_init()` registers both LCD component and DRM master platform drivers.

## Control Flow
Module init first refuses firmware-only DRM mode, then registers the LCD platform driver and the DRM master platform driver. Probe tries OF component probing first; if unavailable, it builds a component match list from platform data and endpoints. Binding selects a graphics memory resource larger than 64 KiB, reserves it, allocates the DRM private state, removes conflicting firmware framebuffers, initializes mode limits and the linear `drm_mm`, binds all LCD/encoder components, initializes vblank, resets mode config, starts polling, registers the DRM device, optionally initializes debugfs, and starts DRM clients. Unbind reverses polling, registration, atomic shutdown, component binding, mode config, linear allocator, and drvdata.

## Dependencies
- Linux aperture, component, platform, OF graph, and module APIs.
- DRM core, atomic helper, ioctl, managed allocation, PRIME, OF, probe helper, vblank, and client setup APIs.
- Local CRTC, framebuffer, GEM, hardware, and ioctl declarations.

## Integration Points
- Uses `armada_lcd_platform_driver` exported from `armada_crtc.c`.
- Framebuffer creation is delegated to `armada_fb_create()`.
- GEM operations come from `armada_gem.c`.
- The linear memory resource backs scanout allocations through `drm_mm`.

## Risks
- Resource selection treats resources above 64 KiB as graphics memory and rejects smaller resources; incorrect platform resources can fail probe.
- Error unwinding must clean up component binding, KMS config, and `drm_mm`.
- Legacy platform-data matching and OF component probing have different endpoint paths.
- Private ioctls remain part of userspace ABI.

## Test/Build Signals
- Build signal is `armada.o` linking all referenced objects.
- Probe should remove conflicting aperture devices, bind components, initialize at least one CRTC, and register a DRM device.
- Runtime signals include working private GEM ioctls, dumb-buffer allocation, vblank init, KMS polling, and optional debugfs entries.
