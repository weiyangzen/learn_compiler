# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_ring.c

## Purpose
This file implements FIFO draining for the MPU6050-family triggered buffer path. It reads complete hardware FIFO frames, timestamps them with the shared timestamp helper, pushes data to the IIO buffer, and resets FIFO on overflow or read errors.

## Important APIs/data structures
- `inv_mpu6050_read_fifo()` is the IRQ poll function used by triggered buffer setup.
- `inv_reset_fifo()` disables and re-enables FIFO through `inv_mpu6050_prepare_fifo()`.
- `INV_MPU6050_OUTPUT_DATA_SIZE`, FIFO byte-size constants, and chip config flags determine frame size.

## Control flow
The IRQ poll function locks state, exits if no FIFO-producing sensors are enabled, computes bytes per datum from enabled accel/gyro/temp/mag fields, reads FIFO count, resets FIFO if near overflow, truncates to complete frames, updates timestamp interpolation from the poll timestamp and sample period, bulk reads FIFO data, skips configured initial samples, copies each frame into a zeroed stack buffer, pops timestamps, and pushes frames to IIO. All exits notify the trigger.

## Dependencies
It depends on `inv_mpu_iio.h`, regmap FIFO registers, `inv_mpu6050_prepare_fifo()`, IIO timestamp helper, triggered buffer infrastructure, mutexes, and byteorder helpers.

## Integration points
`inv_mpu_core_probe()` installs this function via `devm_iio_triggered_buffer_setup()` when an IRQ is available. Core scan masks and FIFO preparation determine which sensors produce bytes for this reader.

## Risks
Frame-size computation must match FIFO enable bits exactly or samples desynchronize. Overflow detection intentionally resets when only three frames remain free to handle read latency. If `bytes_per_datum` were zero, division would be unsafe, but the function exits first when no data sensors are enabled.

## Test/build signals
Runtime signals include successful triggered buffer capture, monotonically sensible timestamps, no kernel data leakage from partial frames, FIFO reset warnings only on real overflow, and trigger completion on all paths.
