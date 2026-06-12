# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.h

## Purpose
This header declares shared FIFO buffering data structures and functions for the InvenSense ICM-426xx driver.

## Important APIs/Data Structures
- `INV_ICM42600_SENSOR_GYRO`, `INV_ICM42600_SENSOR_ACCEL`, and `INV_ICM42600_SENSOR_TEMP` define FIFO sensor-enable bits.
- `struct inv_icm42600_fifo` stores FIFO reference count, enable bits, FIFO period, requested/effective watermarks, byte count, sample counters, and a DMA-aligned data buffer.
- `struct inv_icm42600_fifo_sensor_data` represents packed big-endian X/Y/Z sensor samples.
- `inv_icm42600_fifo_get_sensor_data()` converts one big-endian sample to CPU-endian `s16`.
- `inv_icm42600_fifo_is_data_valid()` rejects the all-axes invalid sentinel.
- Function declarations cover packet decode, buffer setup ops, FIFO init, period/watermark updates, FIFO enable, FIFO read/parse, and hardware FIFO flush.

## Control Flow
There is no standalone executable control flow except inline sample conversion/validity helpers. The header defines the shared FIFO contract used by buffer, accel, gyro, and core IRQ paths.

## Dependencies
- Includes kernel bits helpers.
- Forward-declares `struct inv_icm42600_state`.
- Exposes `struct iio_buffer_setup_ops` through an extern declaration used by sensor IIO devices.

## Integration Points
- Included by `inv_icm42600.h`, `inv_icm42600_accel.c`, and `inv_icm42600_buffer.c`.
- Accel and gyro parsers use `inv_icm42600_fifo_sensor_data` and validity helpers.
- The shared state embeds `struct inv_icm42600_fifo`.

## Risks
- The FIFO data buffer size is fixed at 2080 bytes to cover 2 KiB FIFO plus read cache; changes must match hardware limits and read behavior.
- The invalid sample sentinel is all axes equal to `-32768`; callers must use the helper to avoid forwarding invalid FIFO samples.
- Watermark fields distinguish requested and effective values; mixing them can break timestamp reconstruction.

## Test/Build Signals
- Build validation comes from all ICM42600 shared objects including this header consistently.
- Runtime validation is visible through FIFO reads, sample counts, valid-data filtering, and hardware FIFO flush behavior.
