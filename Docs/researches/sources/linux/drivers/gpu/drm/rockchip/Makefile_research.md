# Research: sources/linux/drivers/gpu/drm/rockchip/Makefile

## Purpose
This Makefile composes the Rockchip DRM module object from core objects and optional display block objects selected by Kconfig.

## Important APIs/data structures
The main object list is `rockchipdrm-y`, which always includes `rockchip_drm_drv.o`, `rockchip_drm_fb.o`, and `rockchip_drm_gem.o`. Conditional object additions use `rockchipdrm-$(CONFIG_...)` for VOP/VOP2, DP, HDMI, DSI, LVDS, RGB, and RK3066 HDMI support. The final build target is `obj-$(CONFIG_DRM_ROCKCHIP) += rockchipdrm.o`.

## Control flow
Kbuild expands the conditional object variables based on active config symbols. Enabled feature objects are linked into the same `rockchipdrm` composite object, so their platform driver symbols can be referenced by the core registration code.

## Dependencies
This file depends on the symbol names defined in `Kconfig` and on corresponding source files existing in the same directory. It assumes helper libraries selected by Kconfig provide external symbols used by those objects.

## Integration points
The Makefile is tightly coupled to `rockchip_drm_drv.c`, whose initialization function conditionally registers platform drivers matching the optional objects. It is also the bridge between Kconfig feature selection and compiler/linker inputs.

## Risks
If an object is omitted here but referenced by `rockchip_drm_drv.c`, enabled configs can fail to link. If an object is included without correct Kconfig dependency selection, compile failures can occur in bridge wrapper files. Keeping object names synchronized with platform driver symbol names is essential.

## Test/build signals
Build tests should toggle each `CONFIG_ROCKCHIP_*` symbol and confirm the expected object is compiled and linked into `rockchipdrm`. `make W=1` or targeted DRM builds should catch stale object names and missing source files.
