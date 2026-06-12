# Research: sources/linux/drivers/misc/lis3lv02d/Kconfig

## Purpose

This Kconfig fragment declares transport-specific options for STMicroelectronics LIS3LV02D-family accelerometers connected over SPI or I2C. Each transport selects the shared `SENSORS_LIS3LV02D` core.

## Important APIs/Data Structures

- `config SENSORS_LIS3_SPI` builds the SPI glue driver and selects the common LIS3 core.
- `config SENSORS_LIS3_I2C` builds the I2C glue driver and selects the common LIS3 core.
- Both options describe sysfs access through `/sys/devices/faux/lis3lv02d` and input-device joystick behavior.

## Control Flow

- Enabling either transport causes the Makefile to build the transport object plus the selected core object.
- SPI depends on `!ACPI`, `SPI_MASTER`, and `INPUT`.
- I2C depends on `I2C` and `INPUT`.

## Dependencies

- The common core symbol `SENSORS_LIS3LV02D` is selected but defined outside this fragment.
- Both transport drivers require the Linux input subsystem because the core registers an accelerometer input device.
- SPI excludes ACPI, matching assumptions in the SPI glue layer and platform-data usage.

## Integration Points

- Kernel configuration controls whether I2C and/or SPI LIS3 devices can bind.
- Module names documented here match the Makefile outputs: `lis3lv02d`, `lis3lv02d_spi`, and `lis3lv02d_i2c`.

## Risks

- Since each transport selects the same global core, building multiple transports is possible, but the code uses a global `lis3_dev` instance and is not naturally multi-instance.
- Dependency changes must preserve input-subsystem availability because the core does not make joystick registration optional at build time.

## Test/Build Signals

- `CONFIG_SENSORS_LIS3_SPI=m` should build `lis3lv02d.o` and `lis3lv02d_spi.o`.
- `CONFIG_SENSORS_LIS3_I2C=m` should build `lis3lv02d.o` and `lis3lv02d_i2c.o`.
- Menu help should remain consistent with sysfs and input functionality provided by the core.
