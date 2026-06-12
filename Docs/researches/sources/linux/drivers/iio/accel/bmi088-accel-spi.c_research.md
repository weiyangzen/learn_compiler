# Research: sources/linux/drivers/iio/accel/bmi088-accel-spi.c

## Purpose

This file is the SPI transport wrapper for the shared BMI088 accelerometer core. It implements the BMI088-specific SPI regmap bus behavior, including read-address marking and the dummy byte required by the device.

## Important APIs/Data Structures

`bmi088_regmap_spi_write()` forwards writes to `spi_write()`. `bmi088_regmap_spi_read()` sets bit 7 of the register address and sends an extra dummy byte before reading values. These are packaged in `bmi088_regmap_bus`. `bmi088_accel_probe()` creates a regmap with this bus and calls `bmi088_accel_core_probe()`.

## Control Flow

SPI probe obtains the SPI ID, initializes a custom regmap with `devm_regmap_init()`, then delegates to the shared core with the selected chip type and IRQ. Remove delegates to `bmi088_accel_core_remove()`. The driver binds OF compatibles and SPI IDs for BMI085, BMI088, and BMI090L accelerometer functions.

## Dependencies

The wrapper depends on SPI core APIs, regmap custom bus support, module matching, and exported BMI088 core symbols. PM integration uses `bmi088_accel_pm_ops`.

## Integration Points

It registers as `bmi088_accel_spi` and imports namespace `IIO_BMI088`. The custom regmap bus is the main integration point: the core can use normal regmap reads/writes without knowing about BMI088 SPI framing quirks.

## Risks

Incorrect dummy-byte or read-bit handling would make all core register reads fail or return shifted data. Like the I2C wrapper, it assumes `spi_get_device_id()` supplies a valid type. There is no wrapper-specific handling for IRQs beyond passing the IRQ value to the core.

## Test/Build Signals

Build with SPI and BMI088 core support. Runtime validation should include successful chip ID read over SPI, raw axis and temperature reads, scale/ODR writes, runtime suspend/resume, and remove-time power-down.
