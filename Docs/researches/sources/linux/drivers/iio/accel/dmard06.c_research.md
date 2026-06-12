# Research: sources/linux/drivers/iio/accel/dmard06.c

## Purpose

This is an I2C IIO driver for Domintech DMARD05, DMARD06, and DMARD07 accelerometers. It exposes direct acceleration and temperature channels and applies chip-specific scale/raw conversion.

## Important APIs/Data Structures

`struct dmard06_data` stores the I2C client and detected chip ID. `dmard06_channels[]` includes X/Y/Z accel channels and one temperature channel. `dmard06_read_raw()` handles raw, scale, and temperature offset reads. The ID tables bind I2C names and OF compatibles for DMARD05/06/07.

## Control Flow

Probe checks I2C functionality, allocates an IIO device, reads `DMARD06_CHIP_ID_REG`, validates it against the three supported IDs, stores the chip ID, fills direct-mode IIO metadata, and registers the device. Raw reads fetch one byte from the channel register, sign-extend bit 7, and adjust DMARD06 values by shifting right for acceleration. Sleep PM writes the control register to powerdown or normal mode.

## Dependencies

The driver depends on I2C, IIO, module device tables, and simple SMBus byte operations. It has no regmap, runtime PM, trigger, or buffer support.

## Integration Points

It registers as `dmard06` and supports I2C modaliases `dmard05`, `dmard06`, and `dmard07`, plus matching OF compatibles. Userspace sees accel raw/scale and temperature raw/offset.

## Risks

The driver does not explicitly put the device in normal mode during probe; it relies on existing power state until suspend/resume. Raw conversion differs for DMARD06 versus DMARD05/07, so chip-ID detection affects ABI values. Temperature scaling is not provided, only raw and offset.

## Test/Build Signals

Build with I2C and IIO. Runtime checks include functionality check, chip-ID validation for all three IDs, raw accel reads, raw/offset temperature reads, scale differences between DMARD06 and other IDs, and suspend/resume control-register writes.
