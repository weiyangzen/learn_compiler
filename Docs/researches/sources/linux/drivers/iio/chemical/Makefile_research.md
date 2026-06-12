# Research: sources/linux/drivers/iio/chemical/Makefile

## Purpose
This Makefile maps IIO chemical sensor Kconfig symbols to driver objects, including shared cores and bus-specific wrappers.

## Important APIs/data structures
Object mappings include `ags02ma.o`, `atlas-sensor.o`, `atlas-ezo-sensor.o`, `bme680_core.o`, `bme680_i2c.o`, `bme680_spi.o`, `ccs811.o`, `ens160_core.o`, `ens160_i2c.o`, `ens160_spi.o`, `ams-iaq-core.o`, `mhz19b.o`, `pms7003.o`, and SCD30/SPS30/SCD4X-related objects.

## Control flow
There is no runtime flow. Kbuild compiles each object when the corresponding `CONFIG_*` symbol is enabled.

## Dependencies
The file depends on adjacent Kconfig symbol definitions and the Kbuild `obj-$(CONFIG_...)` mechanism.

## Integration points
It links visible user-selected sensor drivers, hidden transport wrappers, and shared core modules into the kernel or modules.

## Risks
If hidden bus wrapper names diverge from Kconfig selects, shared cores will build without transport support. Alphabetical ordering is requested and should be maintained for future additions.

## Test/build signals
Build selected chemical drivers as modules and confirm expected module names for core/wrapper pairs, especially BME680 and ENS160 where multiple objects cooperate.
