# Research: sources/linux/drivers/iio/accel/dmard10.c

## Purpose

This I2C IIO driver supports the Domintech ARD10/DMARD10 three-axis accelerometer. It performs a vendor initialization sequence, exposes direct raw acceleration reads, and reports a fixed scale.

## Important APIs/Data Structures

`struct dmard10_data` stores the I2C client. `dmard10_reset()` implements powerdown reset, OTP load, data-path reset, oscillator setup, AFE/ODR/interrupt configuration, and activation. `dmard10_shutdown()` sends the standby/off sequence. `dmard10_channels[]` maps X/Y/Z to offsets in the block read buffer.

## Control Flow

Probe validates two power-on-reset register values, allocates and initializes the IIO device, runs `dmard10_reset()`, registers a managed shutdown cleanup action, and registers the IIO device. Raw reads block-read eight bytes from `DMARD10_REG_STADR`; individual axis registers are not used because they return zero. The selected `__le16` sample is sign-extended from bit 12. Suspend shuts down the device and resume reruns reset.

## Dependencies

The file depends on I2C master-send and SMBus block-read support, IIO core, and the vendor-defined initialization sequence. It has no regmap, IRQs, buffering, or runtime PM.

## Integration Points

The driver binds the `dmard10` I2C ID and registers a direct-mode IIO device with raw and fixed-scale accel attributes.

## Risks

The initialization sequence is magic-value heavy and comes from an Android driver, so behavioral changes require hardware verification. `i2c_master_send()` return values are only checked for negative errors; short writes are not explicitly rejected. The probe identity check uses reset register defaults instead of a normal chip-ID register.

## Test/Build Signals

Build with I2C and IIO. Runtime checks include validation of POR values, reset sequence success, raw block reads, scale reporting, suspend shutdown, resume reset, and cleanup shutdown during remove/probe failure.
