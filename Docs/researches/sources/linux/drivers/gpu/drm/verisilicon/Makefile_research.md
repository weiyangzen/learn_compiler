# Research: sources/linux/drivers/gpu/drm/verisilicon/Makefile

## Purpose
Builds the Verisilicon DC DRM module from its component source files.

## Important APIs/Data Structures
Defines `verisilicon-dc-objs` as `vs_bridge.o`, `vs_crtc.o`, `vs_dc.o`, `vs_drm.o`, `vs_hwdb.o`, `vs_plane.o`, and `vs_primary_plane.o`.

## Control Flow
Kbuild links those objects into `verisilicon-dc.o` when `CONFIG_DRM_VERISILICON_DC` is enabled.

## Dependencies
Depends on the Kconfig symbol and on every listed object exporting the expected internal driver symbols, such as `vs_drm_initialize()`, `vs_crtc_init()`, `vs_bridge_init()`, and `vs_primary_plane_init()`.

## Integration Points
This file is the integration point between Kconfig selection and the Verisilicon platform driver module. It keeps bridge, CRTC, display-controller probe, hardware database, and plane logic in a single module.

## Risks
Omitting any object would produce unresolved symbols or incomplete runtime behavior. Adding new driver files requires updating this list.

## Test/Build Signals
The build signal is successful generation of `verisilicon-dc.ko` or built-in linkage under `CONFIG_DRM_VERISILICON_DC`.
