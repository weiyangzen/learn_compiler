# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_spi.c

## Purpose
This file is the SPI transport module for MPU6000/MPU6050-family devices. It creates a SPI regmap, disables the chip I2C interface for SPI use, maps SPI/OF/ACPI IDs to chip types, and calls the shared core probe.

## Important APIs/data structures
- `inv_mpu_probe()` is the SPI probe entry point.
- `inv_mpu_i2c_disable()` disables the I2C interface via chip-specific register or `USER_CTRL`.
- `inv_mpu_id[]`, `inv_of_match[]`, and `inv_acpi_match[]` enumerate supported SPI-visible devices.
- `inv_mpu_driver` registers the SPI driver.

## Control flow
Probe resolves chip type from SPI ID or firmware match data, initializes `devm_regmap_init_spi()`, and calls `inv_mpu_core_probe()` with `inv_mpu_i2c_disable()` as the bus setup callback. The callback either writes the dedicated `i2c_if` register for chips that have one or sets `INV_MPU6050_BIT_I2C_IF_DIS` in cached `user_ctrl` and writes it.

## Dependencies
It depends on SPI, regmap SPI, module/device tables, firmware properties, IIO state, and shared `inv_mpu_iio.h` definitions for core probe, PM ops, chip enums, and register bits.

## Integration points
The shared core handles power, WHOAMI, IIO channels, FIFO, triggers, and PM. This module imports `IIO_MPU6050` and provides the bus-specific setup needed before normal core operation over SPI.

## Risks
Disabling I2C is essential on shared-interface chips; failure can leave bus contention or wrong serial mode. Some variants are absent from SPI support compared with I2C, so tables must stay intentional. Match ordering chooses SPI ID before firmware match.

## Test/build signals
Build signals include successful `inv-mpu6050-spi` module linkage. Runtime signals include successful probe on supported SPI IDs, correct WHOAMI in core, stable register access after I2C disable, and working raw/buffered IIO data.
