# Research: sources/linux/drivers/gpu/drm/meson/Makefile

## Purpose
`Makefile` lists the object composition for the Meson DRM core module and optional HDMI/DSI bridge modules.

## Important APIs/Data Structures
`meson-drm-y` aggregates the core driver objects: driver, plane, CRTC, CVBS encoder, VIU/VPP/VENC/VCLK, overlay, RDMA, AFBCD, HDMI encoder, and DSI encoder support. `obj-$(CONFIG_DRM_MESON)` builds the aggregate `meson-drm.o`. Optional `obj-$(CONFIG_DRM_MESON_DW_HDMI)` and `obj-$(CONFIG_DRM_MESON_DW_MIPI_DSI)` build the Synopsys HDMI and MIPI DSI glue objects.

## Control Flow
There is no runtime control flow. Kbuild expands the object lists according to the Kconfig symbols and links the selected objects into modules or built-in code.

## Dependencies
The file depends on Kbuild variables populated by `Kconfig`: `CONFIG_DRM_MESON`, `CONFIG_DRM_MESON_DW_HDMI`, and `CONFIG_DRM_MESON_DW_MIPI_DSI`.

## Integration Points
The Makefile is the build glue for `meson_drv.c`, `meson_crtc.c`, and related Meson display pipeline files. It ties optional HDMI/DSI bridge glue into the same directory without folding them into the core aggregate object.

## Risks
Adding a new source file without updating `meson-drm-y` or the relevant `obj-*` line will silently omit it from builds. Optional encoder objects are included in `meson-drm-y`, while the DW controller glue is separate, so config changes must preserve symbol availability across those boundaries.

## Test/Build Signals
Build validation is successful compilation with `DRM_MESON=y/m`, with HDMI and DSI options enabled and disabled independently. Link errors for missing Meson symbols or absent optional glue indicate Makefile/Kconfig mismatch.
