# Research: sources/linux/drivers/gpu/drm/kmb/Makefile

## Purpose
This Makefile declares the object composition for the Keem Bay DRM display driver.

## Important APIs/Data Structures
It defines `kmb-drm-y` as `kmb_drv.o kmb_plane.o kmb_crtc.o kmb_dsi.o` and attaches `kmb-drm.o` to `CONFIG_DRM_KMB_DISPLAY`.

## Control Flow
Kernel kbuild expands the composite object list into per-source compilation, then links the composite into the built-in image or module according to the Kconfig tristate.

## Dependencies
It depends on `sources/linux/drivers/gpu/drm/kmb/Kconfig` defining `CONFIG_DRM_KMB_DISPLAY` and on the four listed C files compiling together.

## Integration Points
The composite object exports the platform driver from `kmb_drv.c` and includes the CRTC, plane, and DSI helper implementations needed by that driver.

## Risks
Leaving out any object breaks internal references such as `kmb_setup_crtc`, `kmb_plane_init`, `kmb_dsi_*`, or the platform driver. Adding objects here changes module contents and probe behavior.

## Test/Build Signals
`make drivers/gpu/drm/kmb/` or a kernel build with `CONFIG_DRM_KMB_DISPLAY` enabled should compile and link `kmb-drm.o`.
