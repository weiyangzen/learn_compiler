# Research: sources/linux/drivers/media/pci/mgb4/Makefile

## Purpose
`mgb4/Makefile` defines how the MGB4 driver is built from its component objects.

## Important APIs/Data Structures
It assigns the object list to `mgb4-y` and links the aggregate module/object under `obj-$(CONFIG_VIDEO_MGB4) += mgb4.o`.

## Control Flow
There is no runtime control flow. During kbuild, enabling `CONFIG_VIDEO_MGB4` compiles core, DMA, I2C, register, sysfs, trigger, VIN, VOUT, and CMT source files into one driver.

## Dependencies
It depends on the Kbuild system and the `CONFIG_VIDEO_MGB4` symbol from `Kconfig`.

## Integration Points
The object aggregation ensures `mgb4_core.c` can call helper functions implemented in sibling files and that one PCI module exports the whole MGB4 feature set.

## Risks
Omitting a source file from `mgb4-y` causes unresolved symbols or missing runtime features. Adding an object without guarding dependencies can break configurations.

## Test/Build Signals
The primary signal is a successful kernel/module build with `CONFIG_VIDEO_MGB4` enabled and no unresolved local symbols.
