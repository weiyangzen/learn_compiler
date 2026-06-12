# Research: sources/linux/drivers/iio/accel/dmard09.c

## Purpose

This simple I2C IIO driver supports the Domintech DMARD09 three-axis accelerometer. It exposes direct raw acceleration channels.

## Important APIs/Data Structures

`struct dmard09_data` stores the I2C client. `dmard09_channels[]` defines X/Y/Z channels with per-channel raw and shared scale masks, although the read callback only implements raw reads. `DMARD09_BUF_LEN` and axis offsets describe the block read layout from the status register.

## Control Flow

Probe allocates an IIO device, stores the I2C client, reads and validates `DMARD09_REG_CHIPID`, fills direct-mode IIO metadata, and registers the device. Raw reads perform a block read starting at `DMARD09_REG_STAT` because individual axis registers are cached by the chip. The selected axis is extracted as little-endian 16-bit data, lower status bits are removed by shifts, and the result is sign-extended through signed shifts.

## Dependencies

The file depends on Linux I2C, IIO core, module registration, and unaligned little-endian helpers. It has no PM ops, regmap, interrupts, buffer support, or event handling.

## Integration Points

It registers as the `dmard09` I2C driver and exposes three IIO accel channels. Probe uses a fixed chip ID value `0x95`.

## Risks

The channel spec advertises `IIO_CHAN_INFO_SCALE`, but `dmard09_read_raw()` does not implement scale and returns `-EINVAL` for non-raw masks. The block-read requirement is easy to break if later refactoring tries per-axis register reads. There is no suspend/resume handling.

## Test/Build Signals

Build with I2C and IIO. Runtime checks include chip-ID validation, raw X/Y/Z reads through the status block path, expected sign extension, and confirming userspace behavior for the advertised but unsupported scale attribute.
