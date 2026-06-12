# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_g2d.h

## Purpose
This header declares the G2D ioctl and per-file lifecycle hooks for the Exynos DRM driver, with stubs when G2D support is disabled.

## Important APIs/data structures
- `exynos_g2d_get_ver_ioctl()` reports G2D hardware version.
- `exynos_g2d_set_cmdlist_ioctl()` accepts and validates command lists.
- `exynos_g2d_exec_ioctl()` submits prepared command lists.
- `g2d_open()` and `g2d_close()` initialize and clean per-file G2D state.
- Disabled builds return `-ENODEV` for ioctls and no-op file lifecycle hooks.

## Control flow
The header uses `#ifdef CONFIG_DRM_EXYNOS_G2D` to choose real declarations or static inline stubs. It has no other runtime logic.

## Dependencies
The declarations rely on DRM device, file, and ioctl data types available at inclusion sites. The real implementation depends on `exynos_drm_g2d.c`.

## Integration points
`exynos_drm_drv.c` includes this header to wire G2D hooks into the DRM open/postclose path and ioctl table. The stubs let the ioctl table compile even when G2D is disabled.

## Risks
The disabled stubs preserve ABI shape but return failure at runtime. Callers must not assume `g2d_open()` allocated any extra state beyond the generic Exynos file private structure when G2D is disabled.

## Test/build signals
Build both `CONFIG_DRM_EXYNOS_G2D` enabled and disabled. Runtime signal for disabled builds is `-ENODEV` from G2D ioctls; enabled builds should exercise command-list and exec paths.
