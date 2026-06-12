# Research: sources/linux/drivers/platform/goldfish/Kconfig

## Purpose
This Kconfig file defines platform support for Goldfish virtual devices, especially the Goldfish QEMU pipe driver used by Android emulator environments.

## Important APIs/Data Structures
The symbols are `GOLDFISH` and `GOLDFISH_PIPE`. `GOLDFISH` is a menu switch that depends on I/O memory and DMA support and defaults from `X86_GOLDFISH`. `GOLDFISH_PIPE` controls the virtual QEMU pipe driver.

## Control Flow
The menu exposes `GOLDFISH_PIPE` only when `GOLDFISH` is enabled. Enabling the pipe symbol causes the Makefile to build `goldfish_pipe.o`.

## Dependencies
The platform menu requires `HAS_IOMEM` and `HAS_DMA`. The pipe driver itself has no additional Kconfig dependencies in this file, but runtime requires the Goldfish virtual device.

## Integration Points
The file integrates with the platform/goldfish Makefile and the Android Goldfish emulator device model.

## Risks
The help text warns non-emulator builds to leave the menu disabled. Enabling the menu alone adds no code, so feature-specific symbols must also be selected.

## Test/Build Signals
Build validation is `CONFIG_GOLDFISH_PIPE=m/y` producing the pipe driver. Runtime validation requires a matching QEMU/Goldfish platform device.
