# Research: sources/linux/drivers/peci/controller/Makefile

## Purpose
Maps PECI controller Kconfig symbols to hardware controller object files.

## Important APIs/data structures
Contains two Kbuild entries: `obj-$(CONFIG_PECI_ASPEED) += peci-aspeed.o` and `obj-$(CONFIG_PECI_NPCM) += peci-npcm.o`.

## Control flow
Kbuild compiles and links each controller object only when the corresponding configuration symbol is built-in or modular.

## Dependencies
Depends on `drivers/peci/controller/Kconfig` for symbol definitions and on the source files implementing the listed objects.

## Integration points
This file is reached from the parent PECI Makefile's controller subdirectory descent. It links selected controller drivers into the kernel image or modules so they can register with the PECI core.

## Risks
The Makefile is simple; risks are naming mismatches between source files, object names, and Kconfig symbols. Adding new controller options requires updating both Kconfig and this Makefile.

## Test/build signals
With `CONFIG_PECI_ASPEED=m/y`, `peci-aspeed.o` should build. With `CONFIG_PECI_NPCM=m/y`, `peci-npcm.o` should build.
