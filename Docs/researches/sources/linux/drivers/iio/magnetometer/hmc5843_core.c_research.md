# Research: sources/linux/drivers/iio/magnetometer/hmc5843_core.c

## Purpose
This file is the shared IIO core for Honeywell HMC5843/HMC5883/HMC5883L/HMC5983 magnetometers. It implements variant-specific channel layout, scale and sampling-frequency controls, measurement configuration attributes, direct reads, triggered buffers, and sleep/resume behavior.

## Important APIs/Data Structures
`struct hmc5843_chip_info` holds per-variant channel definitions and scale/rate lookup tables. `struct hmc5843_data` is declared in the header and populated here with device, regmap, lock, variant, orientation, and scan buffer. Key functions are `hmc5843_init()`, `hmc5843_read_measurement()`, `hmc5843_read_raw()`, `hmc5843_write_raw()`, `hmc5843_trigger_handler()`, `hmc5843_common_probe()`, and `hmc5843_common_remove()`.

## Control Flow
The common probe allocates IIO state, assigns variant tables, reads mount matrix, initializes the chip by validating ID bytes `H43`, setting normal measurement, default sample rate, default gain, and continuous-conversion mode, then sets up the triggered buffer and registers IIO. Direct reads wait for data-ready, bulk-read all three big-endian axis values, and return the selected axis. Buffer handling performs the same wait/read and pushes the scan buffer.

## Dependencies
The core depends on regmap, IIO triggered buffers, mount-matrix properties, mutexes, and the I2C/SPI wrappers for transport regmap setup. PM operations switch the chip between sleep and continuous-conversion modes.

## Integration Points
It exports `hmc5843_common_probe()` and `hmc5843_common_remove()` in namespace `IIO_HMC5843`, and exports simple PM ops. IIO users get X/Y/Z magnetic channels, scale and sampling frequency attributes, measurement-configuration enum, mount matrix, and buffered scans.

## Risks
HMC5883/HMC5983 channel order swaps Y/Z, so variant selection must be correct. Scale and sample-frequency indexing assumes register values remain within lookup-table bounds. The wait loop can block for up to roughly three seconds before reporting not-ready.

## Test/Build Signals
Build through both I2C and SPI wrapper configs. Runtime checks should validate ID bytes, variant channel ordering, scale/rate writes and availability output, measurement-configuration enum, direct reads, triggered buffers, mount matrix, and suspend/resume mode changes.
