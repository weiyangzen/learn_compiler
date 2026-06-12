# Research: sources/linux/drivers/staging/iio/addac/Makefile

## Purpose
This Makefile builds the ADT7316/ADT7516 shared core and selected bus wrapper objects.

## Important APIs/Data Structures
It maps `CONFIG_ADT7316` to `adt7316.o`, `CONFIG_ADT7316_SPI` to `adt7316-spi.o`, and `CONFIG_ADT7316_I2C` to `adt7316-i2c.o`.

## Control Flow
kbuild compiles the shared object and whichever transport objects are selected by Kconfig.

## Dependencies
It depends on the local Kconfig symbols and the three source files existing with matching object names.

## Integration Points
The Makefile links the split ADT7316 family driver into the kernel build.

## Risks
The bus wrappers depend on symbols exported by the core, so configurations and link ordering must keep the core available whenever a wrapper is built.

## Test/Build Signals
Signals include successful compilation of `adt7316.o`, `adt7316-spi.o`, and/or `adt7316-i2c.o` according to the selected symbols.
