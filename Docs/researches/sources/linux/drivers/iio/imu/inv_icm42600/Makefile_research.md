# Research: sources/linux/drivers/iio/imu/inv_icm42600/Makefile

## Purpose
This Makefile composes the InvenSense ICM-426xx shared driver and bus transport modules from Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_INV_ICM42600) += inv-icm42600.o` builds the shared core aggregate.
- The shared aggregate includes `inv_icm42600_core.o`, `inv_icm42600_gyro.o`, `inv_icm42600_accel.o`, `inv_icm42600_temp.o`, and `inv_icm42600_buffer.o`.
- `obj-$(CONFIG_INV_ICM42600_I2C) += inv-icm42600-i2c.o` builds the I2C transport aggregate.
- `obj-$(CONFIG_INV_ICM42600_SPI) += inv-icm42600-spi.o` builds the SPI transport aggregate.

## Control Flow
There is no runtime control flow. The Makefile determines which common and bus-specific objects are linked into each module.

## Dependencies
- Driven by `CONFIG_INV_ICM42600`, `CONFIG_INV_ICM42600_I2C`, and `CONFIG_INV_ICM42600_SPI`.
- The aggregate assumes gyro, accel, temperature, and buffer code are all part of the shared core.

## Integration Points
- Transport modules link against exported core regmap configs, PM ops, and probe entry points.
- The shared core integrates sensor-specific IIO devices and common FIFO parsing.

## Risks
- Removing one shared object can break cross-file calls, especially between buffer parsing and gyro/accel parsers.
- Bus modules are separate aggregates, so namespace/export consistency is needed between transport and core objects.

## Test/Build Signals
- Build `CONFIG_INV_ICM42600=m` with both I2C and SPI transports and verify all aggregate objects link.
