# Research: sources/linux/drivers/iio/gyro/itg3200_buffer.c

## Purpose
This file supplies optional triggered-buffer and data-ready trigger support for the ITG3200 I2C gyroscope driver.

## Important APIs/Data Structures
- `itg3200_read_all_channels()` bulk-reads temperature and three angular velocity values.
- `itg3200_trigger_handler()` pushes scanned samples with timestamps.
- `itg3200_buffer_configure()` and `itg3200_buffer_unconfigure()` set up and tear down triggered buffers.
- `itg3200_probe_trigger()` and `itg3200_remove_trigger()` manage the data-ready IIO trigger.

## Control Flow
When buffer support is configured, core probe calls buffer and trigger setup. The trigger handler reads all channels from consecutive registers, pushes active scan data to IIO buffers, and notifies trigger completion. Trigger enable/disable writes the device interrupt configuration through core register helpers.

## Dependencies
This file depends on IIO triggered-buffer APIs, IIO trigger APIs, I2C access through the ITG3200 core state, and register helper functions declared/defined in `itg3200_core.c`.

## Integration Points
The gyro Makefile includes this object in `itg3200` only when `CONFIG_IIO_BUFFER` is enabled. It integrates with the core driver's channel definitions and available scan masks.

## Risks
The buffer path reads a fixed packed set of channels and must stay aligned with the core channel order. Trigger state writes must match interrupt register semantics or buffered capture can stall.

## Test/Build Signals
Build with `CONFIG_ITG3200` and `CONFIG_IIO_BUFFER=y` to include this file, and with buffer disabled to verify the core-only path. Runtime signals include trigger registration, interrupt enable/disable, and timestamped buffered samples.
