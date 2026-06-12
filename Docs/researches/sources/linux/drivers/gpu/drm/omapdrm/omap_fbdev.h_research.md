# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_fbdev.h

## Purpose
This header declares fbdev-emulation hooks for omapdrm and provides compile-time stubs when DRM fbdev emulation is disabled.

## Important APIs/Data Structures
When `CONFIG_DRM_FBDEV_EMULATION` is enabled, it declares `omap_fbdev_driver_fbdev_probe()`, defines `OMAP_FBDEV_DRIVER_OPS` to set `.fbdev_probe`, and declares `omap_fbdev_setup()`. Otherwise, it defines `.fbdev_probe = NULL` and an empty inline `omap_fbdev_setup()`.

## Control Flow
There is no executable flow except the disabled-config inline stub. The macro is consumed in the `drm_driver` initializer so fbdev support is conditionally compiled into the driver.

## Dependencies
The header uses forward declarations for DRM device, fb helper, and surface size types, avoiding heavy includes. Implementation details live in `omap_fbdev.c`.

## Integration Points
`omap_drv.c` includes this header to populate driver ops and call setup after DRM registration. `omap_fbdev.c` implements the enabled configuration.

## Risks
Callers must not assume fbdev state exists when `CONFIG_DRM_FBDEV_EMULATION` is disabled. The macro-based driver op must stay in sync with DRM driver struct field names.

## Test/Build Signals
Build signals include successful builds with fbdev emulation enabled and disabled. Runtime signals with fbdev enabled include successful fbdev probe/setup; with it disabled, no fbdev helper should be registered.
