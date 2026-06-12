# Research: sources/linux/drivers/platform/goldfish/Makefile

## Purpose
This Makefile builds Goldfish platform-specific drivers.

## Important APIs/Data Structures
The only object mapping is `obj-$(CONFIG_GOLDFISH_PIPE) += goldfish_pipe.o`.

## Control Flow
Kbuild includes the Goldfish pipe driver when `CONFIG_GOLDFISH_PIPE` is enabled.

## Dependencies
Dependencies are provided by the adjacent Kconfig and by the `goldfish_pipe.c` source.

## Integration Points
This file connects the Goldfish platform menu to the QEMU pipe misc device driver.

## Risks
There is no composite module or conditional sub-object complexity. Any missing dependency would surface from the driver compile itself.

## Test/Build Signals
Expected build artifact is `goldfish_pipe.ko` when configured as a module.
