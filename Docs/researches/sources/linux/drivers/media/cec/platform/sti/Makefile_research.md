# Research: sources/linux/drivers/media/cec/platform/sti/Makefile

## Purpose
This Makefile includes the STIH4xx CEC platform driver in the kernel build.

## Important APIs/Data Structures
It maps `CONFIG_CEC_STI` to the object `stih-cec.o`.

## Control Flow
There is no runtime flow. Kbuild compiles `stih-cec.c` when `CONFIG_CEC_STI` is enabled.

## Dependencies
It depends on the relevant Kconfig symbol and the source file existing in this directory.

## Integration Points
It is the build entry for the STIH4xx CEC driver that registers the `stih-cec` platform driver.

## Risks
Incorrect object naming or configuration linkage would silently omit the driver from builds.

## Test/Build Signals
Successful builds with `CONFIG_CEC_STI=y` or `m` should produce `stih-cec.o`.
