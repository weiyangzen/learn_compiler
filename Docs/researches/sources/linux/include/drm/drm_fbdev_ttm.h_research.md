# Research: sources/linux/include/drm/drm_fbdev_ttm.h

## Purpose
`drm_fbdev_ttm.h` provides a fbdev probe hook macro for drivers using TTM-backed GEM objects.

## Important APIs/Data Structures
With `CONFIG_DRM_FBDEV_EMULATION`, it declares `drm_fbdev_ttm_driver_fbdev_probe()`. `DRM_FBDEV_TTM_DRIVER_OPS` sets `.fbdev_probe` to that function, or to NULL when fbdev emulation is disabled.

## Control Flow
TTM drivers add the macro to their `drm_driver` initializer. fbdev setup invokes the probe callback to allocate a fbdev framebuffer through TTM-compatible helpers.

## Dependencies
It includes `linux/stddef.h` and forward-declares `drm_fb_helper` plus `drm_fb_helper_surface_size`.

## Integration Points
It bridges `drm_fb_helper`, `drm_driver.fbdev_probe`, and TTM/GEM framebuffer memory management.

## Risks
Configuration changes remove the callback. TTM placement, mapping, and eviction behavior must remain compatible with a persistent fbdev scanout buffer.

## Test/Build Signals
Build fbdev-enabled and disabled variants. Runtime validation includes fbdev allocation, CPU writes, scanout under memory pressure, suspend/resume, and driver unload cleanup.
