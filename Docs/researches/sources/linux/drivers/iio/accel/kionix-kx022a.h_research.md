# Research: sources/linux/drivers/iio/accel/kionix-kx022a.h

## Purpose

This header defines the KX022A-family shared register constants, chip metadata structure, exported chip-info objects, and internal probe entry point used by the I2C and SPI wrappers.

## Important APIs/Data Structures

The header defines register addresses and bit masks for KX022A-like and KX132-like register maps, including WHO_AM_I, control, ODR, output, interrupt, FIFO, and reset registers. `struct kx022a_chip_info` is the central abstraction: it carries device name, regmap config, scale table, channels, FIFO properties, identity registers, control/register addresses, interrupt registers, output base, and a FIFO byte-count callback. Exported chip-info objects cover KX022A, KX132, KX134, KX132ACR-LBZ, and KX134ACR-LBZ.

## Control Flow

Bus wrappers select a `kx022a_chip_info` from ID or OF match data, initialize a regmap using `chip_info->regmap_config`, then call `kx022a_probe_internal()`. The core uses the chip-info fields to perform variant-independent reset, configuration, read, trigger, and FIFO operations.

## Dependencies

The header depends on Linux bit macros and regmap declarations. It forward-declares `struct device` and `struct kx022a_data` so the FIFO callback can be typed without exposing the full private structure.

## Integration Points

This is the only compile-time contract between bus wrappers and `kionix-kx022a.c`. Match table `driver_data` and OF `.data` entries point directly at the exported chip-info objects declared here.

## Risks

The header has many shared masks that are reused across related chips; incorrect reuse can silently program the wrong register bit. Some macros encode variant-specific names with similar semantics but different addresses, so additions need careful chip-info mapping rather than ad hoc register use in bus wrappers.

## Test/Build Signals

Build signals are successful compilation of core plus I2C/SPI wrappers. New variants should be tested by adding register constants, a chip-info object, bus match entries, and verifying WHO_AM_I, reset, raw reads, FIFO byte count, interrupt routing, and scale table behavior.
