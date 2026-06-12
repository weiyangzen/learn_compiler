# Research: sources/linux/drivers/iio/accel/Makefile

## Purpose
This Makefile maps accelerometer Kconfig symbols to the corresponding IIO accelerometer driver objects. It covers self-contained drivers and split core/bus driver families.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADIS16201) += adis16201.o` and `obj-$(CONFIG_ADIS16209) += adis16209.o` build the self-contained ADIS SPI drivers.
- `obj-$(CONFIG_ADXL313) += adxl313_core.o`, with separate I2C and SPI frontend objects selected by `ADXL313_I2C` and `ADXL313_SPI`.
- `obj-$(CONFIG_ADXL345) += adxl345_core.o`, with separate I2C and SPI frontend objects selected by `ADXL345_I2C` and `ADXL345_SPI`.
- `obj-$(CONFIG_ADXL355) += adxl355_core.o`, with separate I2C and SPI frontend objects selected by `ADXL355_I2C` and `ADXL355_SPI`.
- Additional entries continue the accelerometer driver list alphabetically and include both single-object and core/frontend split patterns.

## Control Flow
Kbuild evaluates each `CONFIG_*` symbol from `drivers/iio/accel/Kconfig`. For split ADXL families, a selected bus frontend causes both the hidden core object and the bus object to be built. For self-contained drivers, one symbol maps to one object.

## Dependencies
- Kconfig symbols from `drivers/iio/accel/Kconfig`.
- Shared IIO, regmap, I2C, SPI, buffer, and trigger APIs as required by individual objects.
- Kbuild ordering and module aggregation rules.

## Integration Points
- Connects ADXL bus-frontends to their exported core modules.
- Ensures `drivers/iio/Makefile` recursion into `accel/` reaches all selected accelerometer objects.
- Preserves module naming expected by Kconfig help text and `MODULE_*` declarations.

## Risks
- Omitting a core object for a split driver produces unresolved symbols for bus frontends.
- Adding objects out of alphabetical order violates the file’s stated maintenance convention.
- Configuration symbol mismatches silently prevent drivers from building even if their source exists.

## Test/Build Signals
- Enabling ADIS16201 or ADIS16209 should compile a single corresponding object.
- Enabling an ADXL frontend should compile both `*_core.o` and the selected bus object.
- `make M=drivers/iio/accel` with selected configs is the focused build check for this file.
