# Research: sources/linux/drivers/peci/Makefile

## Purpose
Defines build objects for the PECI core, PECI CPU driver, and hardware controller subdirectory.

## Important APIs/data structures
`peci-y` aggregates `core.o`, `request.o`, `device.o`, and `sysfs.o` into `peci.o`. `peci-cpu-y` builds `cpu.o` into `peci-cpu.o`. `obj-$(CONFIG_PECI)` and `obj-$(CONFIG_PECI_CPU)` gate those composite objects.

## Control flow
Kbuild includes the controller subdirectory unconditionally with `obj-y += controller/`; individual controller objects remain controlled by that subdirectory's Makefile and Kconfig symbols.

## Dependencies
Depends on Kbuild composite-object syntax and the Kconfig symbols declared in `drivers/peci/Kconfig`.

## Integration points
Connects top-level PECI configuration to compiled core modules. Hardware controller drivers such as `peci-aspeed.o` are delegated to `drivers/peci/controller/Makefile`.

## Risks
Unconditional descent into `controller/` is safe only because controller object entries are config-gated. Missing any component object in `peci-y` would break core functionality or module linkage.

## Test/build signals
`CONFIG_PECI=m/y` should produce `peci` with core/request/device/sysfs pieces. `CONFIG_PECI_CPU=m/y` should produce `peci-cpu`. Controller builds are verified separately in the controller Makefile.
