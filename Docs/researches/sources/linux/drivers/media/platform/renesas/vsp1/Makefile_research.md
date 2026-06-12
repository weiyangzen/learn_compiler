# Research: sources/linux/drivers/media/platform/renesas/vsp1/Makefile

## Purpose
This Makefile defines the object composition for the Renesas VSP1/VSP2 media driver. It builds all VSP1 core, entity, display-list, video, DRM/DU, and processing-block objects into one `vsp1.o` module or built-in object.

## Important APIs/data structures
- `vsp1-y` lists all object files linked into the driver, including `vsp1_drv.o`, `vsp1_entity.o`, `vsp1_pipe.o`, `vsp1_dl.o`, `vsp1_drm.o`, and individual processing entities.
- `obj-$(CONFIG_VIDEO_RENESAS_VSP1) += vsp1.o` ties the aggregate object to the Kconfig option.

## Control flow
There is no runtime control flow. The build system concatenates the listed objects into `vsp1.o` when `CONFIG_VIDEO_RENESAS_VSP1` is enabled.

## Dependencies
It depends on Kbuild semantics and the `CONFIG_VIDEO_RENESAS_VSP1` symbol. The listed objects correspond to source files in the same directory and must remain synchronized with implemented features.

## Integration points
The driver entry point comes from `vsp1_drv.o`, while this file ensures helper objects for entities, display lists, DRM, video nodes, and VSPX/IIF support are present for linking.

## Risks
Omitting an object that provides a referenced create/configure/export symbol will fail the link. Keeping unused objects in the aggregate can also expose code paths on SoCs where features are disabled only at runtime.

## Test/build signals
The primary signal is a successful kernel build with `CONFIG_VIDEO_RENESAS_VSP1=y` or `m`. Link-time resolution of all `vsp1_*` symbols validates that the object list matches the C files.
