# Research: sources/linux/drivers/input/misc/ad714x-i2c.c

## Purpose

This file implements the I2C transport glue for the Analog Devices AD714x capacitive touch sensor core. It supplies big-endian register read/write callbacks and registers the shared core on matching I2C devices.

## Important APIs/Data Structures

- `ad714x_i2c_write()` writes a 16-bit register address plus 16-bit data using `i2c_master_send()`.
- `ad714x_i2c_read()` writes the 16-bit register address, receives 16-bit words, and converts them from big-endian to CPU order.
- `ad714x_i2c_probe()` calls `ad714x_probe()` with bus type `BUS_I2C`, IRQ, and transport callbacks.
- `ad714x_id[]` lists supported I2C device names.

## Control Flow

On I2C probe, the driver delegates to the shared AD714x core with device pointer, bus type, IRQ, and the I2C read/write callbacks. If the core returns a valid chip pointer, it is stored as client data. Reads and writes use the core's transfer buffer for register/data words and log bus errors before returning them.

## Dependencies

The file depends on I2C, input bus constants, PM hooks and definitions from `ad714x.h`, and the shared AD714x core implementation selected by `CONFIG_INPUT_AD714X`.

## Integration Points

It binds to I2C IDs `ad7142_captouch`, `ad7143_captouch`, `ad7147_captouch`, `ad7147a_captouch`, and `ad7148_captouch`. The driver's PM pointer uses `ad714x_pm` from the shared core.

## Risks

The code treats any nonnegative short transfer as success; it does not verify that `i2c_master_send()` or `i2c_master_recv()` transferred the full requested byte count. Endianness conversion must match the AD714x protocol and shared core expectations.

## Test/Build Signals

Signals include I2C device matching, successful `ad714x_probe()` return, client data set, big-endian register access on the bus, and absence of unresolved `ad714x_*` core symbols in modular builds.
