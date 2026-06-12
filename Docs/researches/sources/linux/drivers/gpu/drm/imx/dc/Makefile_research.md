# Research: sources/linux/drivers/gpu/drm/imx/dc/Makefile

## Purpose
This Makefile lists all object files that compose the i.MX8 DC DRM driver module.

## Important APIs/Data Structures
- `imx8-dc-drm-objs` aggregates constant frame, CRTC, display engine, driver core, external destination, frame generator, fetch units, interrupt controller, KMS, layer blend, pixel engine, plane, and timing controller objects.
- `obj-$(CONFIG_DRM_IMX8_DC) += imx8-dc-drm.o` gates the aggregate object on Kconfig.

## Control Flow
kbuild compiles each listed object and links them into `imx8-dc-drm.o` when `DRM_IMX8_DC` is enabled.

## Dependencies
- Depends on `CONFIG_DRM_IMX8_DC` from `dc/Kconfig`.
- Source file names must match the object list.

## Integration Points
- Ensures the component master, all component subdrivers, KMS setup, and IRQ support are linked together.
- Exported `platform_driver` symbols from submodules are collected for registration in `dc-drv.c`.

## Risks
- Omitting a subdevice object causes unresolved symbols or missing component drivers.
- Adding a new hardware block requires updating this aggregate list.

## Test/Build Signals
- Kernel build catches missing objects and unresolved references.
- Module load verifies all aggregated platform drivers are present.
