# Research: sources/linux/drivers/iio/accel/bmi088-accel-core.c

## Purpose

This file is the shared IIO core for Bosch BMI085, BMI088, and BMI090L accelerometers. It implements chip reset/identification, power sequencing, raw acceleration and temperature reads, scale and output-data-rate configuration, runtime PM, and IIO device registration.

## Important APIs/Data Structures

Exports are `bmi088_regmap_conf`, `bmi088_accel_core_probe()`, `bmi088_accel_core_remove()`, and `bmi088_accel_pm_ops` in namespace `IIO_BMI088`. `struct bmi088_accel_chip_info` contains chip name, expected chip ID, channel table, and per-range scale table. `struct bmi088_accel_data` stores the regmap, selected chip info, and a small DMA-aligned buffer for multi-byte register reads.

## Control Flow

`bmi088_accel_core_probe()` allocates an IIO device, stores driver data, initializes the chip, fills channel metadata, sets direct mode, enables runtime PM with autosuspend, and registers the IIO device. Chip init performs dummy reads for SPI enablement, resets the chip, rereads after reset, reads chip ID, and selects a chip table entry. Raw reads resume the device, read temperature or axis registers, and autosuspend. Writes validate requested scale or sampling frequency against static tables before updating range or ODR registers.

## Dependencies

The core depends on regmap with Maple cache, PM runtime, IIO sysfs helpers, unaligned endian helpers, and bus wrappers that provide I2C or custom SPI regmap access. It uses BMI088 register definitions for power control, power configuration, acceleration range, ODR, temperature, and axis output.

## Integration Points

The I2C and SPI wrappers call `bmi088_accel_core_probe()` with a type from their ID table. Userspace receives direct-mode IIO accel channels, a temperature channel, available scale lists, and available sampling frequencies. The shared PM ops are wired into both bus drivers.

## Risks

The core logs but tolerates chip-ID/type mismatches by selecting the detected table where possible or falling back to the requested type. The autosuspend delay comment says startup needs milliseconds while the configured value is `6000`, so maintainers should verify units and intended latency. This file does not configure buffered capture despite defining scan masks.

## Test/Build Signals

Build with either BMI088 I2C or SPI wrapper. Runtime checks include chip reset/ID read, raw X/Y/Z reads, temperature raw/scale/offset reads, scale list/write validation, sampling-frequency list/write validation, and runtime suspend/resume power sequencing.
