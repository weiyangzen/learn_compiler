# Research: sources/linux/drivers/gpu/drm/adp/Makefile

## Purpose

This Makefile builds the Apple Display Pipe DRM driver objects under `CONFIG_DRM_ADP`.

## Important APIs/Data Structures

It defines two module object groups: `adpdrm-y := adp_drv.o` for the display-pipe DRM driver and `adpdrm-mipi-y := adp-mipi.o` for the MIPI DSI companion. The final rule adds both `adpdrm.o` and `adpdrm-mipi.o` when `CONFIG_DRM_ADP` is enabled.

## Control Flow

Kbuild compiles `adp_drv.c` into the `adpdrm` module/built-in object and `adp-mipi.c` into the `adpdrm-mipi` module/built-in object. Both are controlled by the same Kconfig symbol.

## Dependencies

The file depends on `CONFIG_DRM_ADP` from the adjacent Kconfig. Compile dependencies come from the two C files and the DRM/MIPI helpers selected by that symbol.

## Integration Points

This file is reached from `drivers/gpu/drm/Makefile` through `obj-$(CONFIG_DRM_ADP) += adp/`. The two resulting drivers integrate through component and DRM bridge APIs at runtime.

## Risks

The Makefile couples the display-pipe and MIPI companion builds. If a platform only needs one side, the current build still requires both to compile. Object names differ from source names, so module-loading expectations must match `adpdrm` and `adpdrm-mipi`.

## Test/Build Signals

Build signals are successful creation of `adpdrm.o` and `adpdrm-mipi.o` for built-in or module ADP configurations. Runtime signals require both platform drivers to probe and bind through the component/bridge chain.
