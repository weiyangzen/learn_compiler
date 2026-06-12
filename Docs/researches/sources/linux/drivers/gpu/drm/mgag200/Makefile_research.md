# Research: sources/linux/drivers/gpu/drm/mgag200/Makefile

## Purpose
The Makefile defines the object list that composes the `mgag200` DRM module. It ties the shared driver core, mode-setting code, BMC/DDC/output helpers, and all supported G200 variant implementations into one linked object.

## Important APIs/Data Structures
- `mgag200-y` lists all objects compiled into `mgag200.o`.
- `obj-$(CONFIG_DRM_MGAG200) += mgag200.o` gates the module on the Kconfig option.
- Variant objects include `mgag200_g200.o`, `mgag200_g200se.o`, `mgag200_g200wb.o`, `mgag200_g200ev.o`, `mgag200_g200eh.o`, `mgag200_g200eh3.o`, `mgag200_g200eh5.o`, `mgag200_g200er.o`, and `mgag200_g200ew3.o`.

## Control Flow
The build flow is declarative. When `CONFIG_DRM_MGAG200` is enabled, kbuild compiles every listed source file and links them into the single `mgag200` driver object.

## Dependencies
This Makefile depends on `Kconfig` selecting the required DRM and I2C helpers. The object list must include every function referenced by `mgag200_drv.c` and `mgag200_drv.h`, including shared helpers used by variants such as G200EH3/EH5 and G200EW3.

## Integration Points
The object list is the build integration point for PCI dispatch in `mgag200_drv.c`. Each listed variant object contributes a `*_device_create()` constructor used by the PCI probe switch.

## Risks
- Omitting a variant object would create unresolved references from the PCI dispatch path.
- Adding a new PCI ID requires coordinated changes to this Makefile, `mgag200_drv.h`, and `mgag200_drv.c`.
- Because all variants are linked unconditionally with the driver, compile failures in one variant break all mgag200 builds.

## Test/Build Signals
Successful `CONFIG_DRM_MGAG200` builds should compile and link all listed objects into `mgag200.o`. Linker errors are a strong signal of object-list drift from the declarations in `mgag200_drv.h`.
