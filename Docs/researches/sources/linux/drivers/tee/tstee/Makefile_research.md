# Research: sources/linux/drivers/tee/tstee/Makefile

## Purpose

This Makefile wires the Arm Trusted Services TEE driver into the kernel build. It builds `core.o` into the composite module/object `arm-tstee.o` when `CONFIG_ARM_TSTEE` is enabled.

## Important APIs/data structures

- `arm-tstee-objs := core.o` defines the composite object contents.
- `obj-$(CONFIG_ARM_TSTEE) = arm-tstee.o` selects the driver for built-in or module builds.

## Control flow

There is no runtime control flow. Kbuild expands the `obj-*` assignment according to the Kconfig symbol and links the driver from `core.o`.

## Dependencies

The Makefile depends on Kbuild and the Kconfig symbol from `Kconfig`. The source-level dependencies are in `core.c`.

## Integration points

The parent TEE Makefile descends into `tstee/` when configured. The produced module name is `arm-tstee`, matching the driver module declarations in `core.c`.

## Risks

The file currently has one implementation object, so adding more TSTEE source files requires extending `arm-tstee-objs`. The assignment uses `=` rather than `+=`, which is normal here but should be preserved carefully if multiple conditional objects are added.

## Test/build signals

Build signals include `drivers/tee/tstee/core.o` and `arm-tstee.o` appearing when `CONFIG_ARM_TSTEE` is enabled, and no object when it is unset. Module builds should produce `arm-tstee.ko`.
