# Research: sources/linux/drivers/i2c/Makefile

## Purpose
This Makefile maps top-level I2C Kconfig symbols to core objects, helper modules, slave backends, and the algorithm, bus, and mux subdirectories.

## Important APIs/Data Structures
The important build objects are `i2c-core.o`, built from `i2c-core-base.o` and `i2c-core-smbus.o`, plus optional pieces `i2c-core-acpi.o`, `i2c-core-slave.o`, `i2c-core-of.o`, and `i2c-core-of-prober.o`. Other modules include `i2c-boardinfo.o`, `i2c-smbus.o`, `i2c-dev.o`, `i2c-mux.o`, `i2c-atr.o`, `i2c-stub.o`, `i2c-slave-eeprom.o`, and `i2c-slave-testunit.o`.

## Control Flow
Kbuild always descends into `algos/`, `busses/`, and `muxes/` through `obj-y`, while the contents of those directories are controlled by their own Kconfig symbols. Core composition is conditional: ACPI, slave, Open Firmware, and OF dynamic support add extra objects to `i2c-core.o`.

## Dependencies
All dependencies are expressed through the `CONFIG_*` symbols defined in Kconfig. `ccflags-$(CONFIG_I2C_DEBUG_CORE) := -DDEBUG` propagates debug compilation only when the core debug option is enabled.

## Integration Points
This file is the build-side partner of `sources/linux/drivers/i2c/Kconfig`. It integrates lower-level bus and algorithm drivers by entering their subdirectories and exposing the I2C core module layout to the kernel build.

## Risks
Moving objects between `i2c-core-y` and module objects can change exported symbol availability and link ordering. Removing `obj-y += algos/ busses/ muxes/` would silently drop whole driver families even if their Kconfig symbols are selected.

## Test/Build Signals
Build checks should verify `CONFIG_I2C=y` and `CONFIG_I2C=m`, with ACPI, OF, OF_DYNAMIC, and I2C_SLAVE toggled. Debug builds should confirm `-DDEBUG` is applied only to core files when `CONFIG_I2C_DEBUG_CORE=y`.
