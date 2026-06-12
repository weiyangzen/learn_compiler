# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fbdev.h

## Purpose
This header conditionally exposes the Exynos fbdev emulation probe hook and a macro used in the DRM driver ops table.

## Important APIs/data structures
- `exynos_drm_fbdev_driver_fbdev_probe()` is declared when `CONFIG_DRM_FBDEV_EMULATION` is enabled.
- `EXYNOS_DRM_FBDEV_DRIVER_OPS` expands either to `.fbdev_probe = exynos_drm_fbdev_driver_fbdev_probe` or `.fbdev_probe = NULL`.

## Control flow
The header has no runtime control flow. Its preprocessor branch selects whether fbdev support is compiled into the DRM driver ops.

## Dependencies
It forward declares `struct drm_fb_helper` and `struct drm_fb_helper_surface_size`. It depends on DRM driver struct initialization syntax at the inclusion site.

## Integration points
`exynos_drm_drv.c` embeds `EXYNOS_DRM_FBDEV_DRIVER_OPS` in `exynos_drm_driver`. `exynos_drm_fbdev.c` provides the implementation when enabled.

## Risks
The macro directly initializes a struct member, so it must stay aligned with DRM driver API changes. Disabled fbdev support deliberately leaves the hook null, so legacy framebuffer users will not get an emulated device.

## Test/build signals
Build both enabled and disabled fbdev configurations. Runtime signal for enabled builds is fbdev client creation through DRM client setup.
