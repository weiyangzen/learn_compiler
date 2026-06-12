# Research: sources/linux/drivers/misc/lis3lv02d/Makefile

## Purpose

This Makefile maps LIS3LV02D accelerometer configuration symbols to the common core and transport glue object files.

## Important APIs/Data Structures

- `obj-$(CONFIG_SENSORS_LIS3LV02D) += lis3lv02d.o` builds the shared accelerometer core.
- `obj-$(CONFIG_SENSORS_LIS3_SPI) += lis3lv02d_spi.o` builds SPI transport glue.
- `obj-$(CONFIG_SENSORS_LIS3_I2C) += lis3lv02d_i2c.o` builds I2C transport glue.

## Control Flow

- Kbuild includes the common core whenever the selected core symbol is enabled.
- SPI and I2C transport objects are compiled independently based on their own tristate symbols.

## Dependencies

- The Kconfig file selects `SENSORS_LIS3LV02D` from each transport option.
- Transport objects depend on symbols exported by `lis3lv02d.o`.

## Integration Points

- Parent misc-driver build logic includes this directory.
- The transport modules bind bus devices and call into the shared core compiled by this Makefile.

## Risks

- If `SENSORS_LIS3LV02D` is not selected with a transport, the glue modules would miss core symbols.
- Adding another transport requires both a new Kconfig option and a new `obj-*` assignment.

## Test/Build Signals

- Build the I2C option to verify `lis3lv02d_i2c.o` links against `lis3lv02d.o`.
- Build the SPI option to verify `lis3lv02d_spi.o` links against `lis3lv02d.o`.
- Building both transports should not create duplicate core objects.
