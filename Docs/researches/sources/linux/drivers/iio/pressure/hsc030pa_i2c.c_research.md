# Research: sources/linux/drivers/iio/pressure/hsc030pa_i2c.c

## Purpose
This file is the I2C transport wrapper for the Honeywell TruStability HSC/SSC pressure and temperature sensor family. It supplies an I2C receive callback to the shared `hsc030pa` core and registers the I2C driver/device-id tables.

## Important APIs/Data Structures
`hsc_i2c_recv()` fills `struct hsc_data::buffer` with `HSC_REG_MEASUREMENT_RD_SIZE` bytes after the core has requested a measurement. It builds a single `struct i2c_msg` with `I2C_M_RD`. `hsc_i2c_probe()` validates `I2C_FUNC_I2C` and delegates to `hsc_common_probe()`.

## Control Flow
Probe checks adapter capabilities, then calls the common probe with `hsc_i2c_recv`. Reads sleep for `HSC_RESP_TIME_MS`, issue `i2c_transfer()`, treat a short transfer as `-EIO`, and otherwise return the core buffer to common processing.

## Dependencies
The file depends on `hsc030pa.h` for `struct hsc_data`, constants, and `hsc_common_probe()`. It uses the Linux I2C subsystem, IIO core declarations, module/device table helpers, and delay APIs.

## Integration Points
The OF compatible and I2C id are both `honeywell,hsc030pa`/`hsc030pa`. The module imports namespace `IIO_HONEYWELL_HSC030PA`, indicating the core exports common probe symbols there.

## Risks
There is no bus-specific retry or status validation in this wrapper; all validation beyond transfer length is left to the shared core. `msleep_interruptible()` return is ignored, so interrupted sleeps still proceed to I2C transfer.

## Test/Build Signals
Build coverage needs `CONFIG_I2C` plus the HSC IIO driver option that compiles this module. Runtime signals are successful probe on an adapter advertising `I2C_FUNC_I2C` and direct IIO pressure/temperature reads that exercise the common receive callback.

