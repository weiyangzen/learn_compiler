# Research: sources/linux/drivers/iio/accel/st_accel_core.c

## Purpose

This file is the common implementation for a large family of STMicroelectronics-compatible accelerometers. It provides per-chip register settings, shared IIO channel layouts, raw/scale/frequency operations, orientation handling, trigger setup, and the common probe routine used by the I2C and SPI front ends.

## Important APIs/Data Structures

- `st_accel_8bit_channels`, `st_accel_12bit_channels`, and `st_accel_16bit_channels` describe the X/Y/Z accelerometer scan layouts plus timestamp.
- `st_accel_sensors_settings` is the central table of `struct st_sensor_settings`, mapping supported device names to WAI values, output-data-rate registers, power bits, axis-enable masks, full-scale tables, block-data-update bits, data-ready IRQ registers, SPI mode settings, and boot timing.
- `st_accel_read_raw()` returns raw samples through `st_sensors_read_info_raw()`, current gain as scale, and current ODR as sample frequency.
- `st_accel_write_raw()` sets full scale by gain or output data rate using ST common helpers.
- `st_accel_get_settings()` exports the settings lookup by device name.
- `st_accel_common_probe()` exports the shared probe path for bus-specific drivers.

## Control Flow

- Bus front ends allocate `struct st_sensor_data`, attach the matched settings table entry, configure bus access, enable power, and call `st_accel_common_probe()`.
- Common probe sets IIO mode and info callbacks, verifies the chip ID, assigns channel metadata, reads orientation from ACPI `_ONT` or generic mount-matrix firmware data, initializes default full-scale and ODR state, initializes the sensor, allocates buffers, optionally allocates a trigger, and registers the IIO device.
- Direct raw reads and writes are thin wrappers around the ST common sensor framework, using state held in `struct st_sensor_data`.
- ACPI orientation handling interprets ST-specific `_ONT` packages by reordering and flipping a default matrix, then stores an IIO mount matrix exposed through channel ext info.

## Dependencies

- IIO core, sysfs, trigger support, ACPI support when configured, and mutex/slab kernel utilities.
- ST common sensor APIs for settings lookup, ID verification, register access, ODR/full-scale programming, sensor initialization, trigger allocation, debugfs access, and raw reads.
- Local buffer support from `st_accel_buffer.c` through `st_accel_allocate_ring()` and `ST_ACCEL_TRIGGER_SET_STATE`.

## Integration Points

- `st_accel_get_settings()` and `st_accel_common_probe()` are exported in namespace `IIO_ST_SENSORS` for the I2C and SPI modules.
- Userspace sees raw acceleration, scale, sampling frequency, available frequency/scale attributes, mount matrix ext info, and debugfs register access.
- Firmware integration includes OF/ACPI-selected bus devices plus orientation data from ACPI `_ONT` or generic IIO mount-matrix properties.
- The settings table also includes register-compatible non-ST parts such as `sc7a20`.

## Risks

- The settings table is dense and device-specific; wrong WAI, ODR, full-scale, or IRQ fields can make a single model probe but report incorrect data.
- Device-name matching is string-based across bus front ends, `st_accel.h`, and the settings table.
- Orientation fallback returns an error if neither ACPI `_ONT` nor generic mount matrix is available; platform firmware expectations matter.
- Trigger setup depends on IRQ availability and optional buffer/trigger configuration, so behavior changes across kernel configs.
- Some comments note guessed boot times or uncertain gain values, which are calibration-sensitive areas.

## Test/Build Signals

- Build signal: the core must export symbols in `IIO_ST_SENSORS` and compile with optional ACPI, trigger, and buffer configurations.
- Probe signal: `st_sensors_verify_id()`, mount-matrix read, sensor initialization, ring allocation, trigger allocation when IRQ is present, and IIO registration all complete.
- Runtime signal: `in_accel_raw`, `in_accel_scale`, and `sampling_frequency` reflect the selected full scale and ODR.
- Buffer signal: triggered capture uses the shared channel table and common ST trigger handler.
