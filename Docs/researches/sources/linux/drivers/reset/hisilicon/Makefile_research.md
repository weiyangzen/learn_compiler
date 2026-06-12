# Research: sources/linux/drivers/reset/hisilicon/Makefile

## Purpose
This Makefile maps HiSilicon reset Kconfig symbols to driver objects.

## Important APIs/data structures
`obj-$(CONFIG_COMMON_RESET_HI6220)` builds `hi6220_reset.o`, and `obj-$(CONFIG_COMMON_RESET_HI3660)` builds `reset-hi3660.o`.

## Control flow
Kbuild includes each object based on the resolved tristate value of its Kconfig symbol.

## Dependencies
The dependency policy is defined in `hisilicon/Kconfig`; this Makefile only performs object selection.

## Integration points
It is reached because the top-level reset Makefile always descends into the `hisilicon/` directory.

## Risks
A mismatch between symbol names here and in Kconfig would silently prevent driver builds.

## Test/build signals
Successful builds with `CONFIG_COMMON_RESET_HI6220` or `CONFIG_COMMON_RESET_HI3660` confirm object selection.
