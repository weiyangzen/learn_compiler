# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_buffer.c

## Purpose

This file implements hardware FIFO buffering for the ST LSM6DSx family. It supports older pattern FIFOs and newer tagged FIFOs, manages FIFO ODR/decimators/watermarks, resets and calibrates hardware timestamps, and pushes samples into per-sensor IIO buffers.

## Important APIs/Data Structures

- `struct st_lsm6dsx_decimator_entry` and `st_lsm6dsx_decimator_table[]` map decimation factors to hardware values.
- `enum st_lsm6dsx_fifo_tag` identifies tagged FIFO sample sources for gyro, accel, timestamps, and external sensors.
- `st_lsm6dsx_update_decimators()` computes per-sensor samples-in-pattern and timestamp cadence.
- `st_lsm6dsx_update_watermark()` writes a shared FIFO threshold derived from enabled sensors and their watermarks.
- `st_lsm6dsx_read_fifo()` handles pattern FIFO parsing and timestamp application.
- `st_lsm6dsx_read_tagged_fifo()` handles tagged FIFO parsing and source dispatch.
- `st_lsm6dsx_update_fifo()` is the main buffer enable/disable reconfiguration path.
- `st_lsm6dsx_fifo_setup()` attaches kfifo buffers and optional accelerometer FIFO ODR sysfs attribute.

## Control Flow

- Buffer preenable calls the chip-specific `fifo_ops.update_fifo()` callback, normally `st_lsm6dsx_update_fifo(sensor, true)`.
- FIFO updates flush any active FIFO, enable or disable the sensor, program batch ODR, recompute decimators, update watermark, resume FIFO if any sensor remains enabled, and update `hw->fifo_mask`.
- Pattern FIFO reads obtain FIFO depth, align it to the current pattern, bulk-read pattern chunks, copy gyro/accel/external samples according to decimator cadence, parse 3-byte timestamps stored in 6-byte slots, drop filter-settling samples, and push timestamped data.
- Tagged FIFO reads obtain depth, bulk-read tag+sample records, update timestamp on timestamp tags, and dispatch non-timestamp tags to the matching IIO device.
- Hardware timestamp reset stores a fresh software timestamp reference for all sensors and restarts the device timestamp counter.

## Dependencies

- Shared state and settings from `st_lsm6dsx.h`.
- IIO kfifo buffer setup and sysfs helpers.
- Regmap bulk read/write/update operations.
- Chip-specific FIFO register descriptions supplied through `struct st_lsm6dsx_fifo_ops`.

## Integration Points

- Called by core IRQ handling through `hw->settings->fifo_ops.read_fifo`.
- Called during probe by `st_lsm6dsx_fifo_setup()` when an IRQ and FIFO support are available.
- Sensor-hub external devices share the FIFO path through external tags or pattern slots.
- Accelerometer buffers expose an extra writable FIFO sampling-frequency attribute to decouple event ODR from batch ODR.

## Risks

- Pattern FIFO parsing depends on correct `sip`, `decimator`, and settings-table layout; wrong values silently misroute samples.
- Tagged external sensor tags are positional, so enabled external-device ordering must match hardware FIFO tag semantics.
- Timestamp wrap/reset handling is heuristic and depends on threshold checks near counter overflow.
- Watermark computation is shared across all active sensors; one low watermark can increase interrupt rate for all FIFO users.
- FIFO reconfiguration flushes existing data, so frequent enable/disable or ODR changes can drop samples.

## Test/Build Signals

- Build signal: links into the composite `st_lsm6dsx` module.
- FIFO signal: enabling a buffer should set sensor enable, batch ODR, decimators, watermark, and continuous FIFO mode.
- Data signal: pattern and tagged devices should push samples into the correct accelerometer, gyroscope, or external IIO buffer.
- Timestamp signal: pushed samples should use calibrated hardware timestamp offsets from `ts_ref`.
- Sysfs signal: accelerometer hardware FIFO sampling frequency should reject values above the sensor ODR.
