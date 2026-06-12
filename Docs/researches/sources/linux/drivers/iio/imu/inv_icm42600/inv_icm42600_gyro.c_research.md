# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_gyro.c

## Purpose
This file implements the IIO gyroscope device for the ICM-426xx family. It exposes angular velocity channels, the shared temperature channel, raw reads, scale and sampling-frequency controls, calibration bias registers, hardware FIFO watermarks, FIFO flushing, and FIFO packet parsing for buffered gyro samples.

## Important APIs/data structures
- `inv_icm42600_gyro_init()` allocates, configures, buffers, and registers the gyro `iio_dev`.
- `inv_icm42600_gyro_read_raw()`, `write_raw()`, `read_avail()`, and `write_raw_get_fmt()` provide the IIO attribute surface.
- `inv_icm42600_gyro_update_scan_mode()` enables gyro/temp sensors and FIFO write bits for selected scan masks.
- `inv_icm42600_gyro_parse_fifo()` decodes shared FIFO packets and pushes `struct inv_icm42600_gyro_buffer`.
- Scale, ODR, and calibration tables encode userspace-visible values.

## Control flow
Initialization creates a `-gyro` IIO device, selects the chip-specific scale table, initializes timestamp tracking, installs kfifo buffer ops, and registers the device. Direct raw reads claim direct mode, resume runtime PM, enable low-noise gyro mode, read one axis register, reject invalid sentinel values, and autosuspend. Buffered operation uses `update_scan_mode()` to turn on sensors, shared buffer callbacks to control FIFO state, IRQ-side buffer code to fetch FIFO bytes, then `inv_icm42600_gyro_parse_fifo()` to filter valid gyro samples, apply ODR timestamp changes, convert FIFO temperature, and push samples with timestamps.

## Dependencies
It depends on `inv_icm42600.h` for register addresses, chip state, config helpers, and chip IDs; `inv_icm42600_temp.h` for shared temperature reads and channel macros; and `inv_icm42600_buffer.h` for FIFO decoding, watermark updates, and buffer ops. Kernel dependencies include regmap, runtime PM, mutexes, IIO buffers, kfifo setup, and `inv_sensors_timestamp`.

## Integration points
The core probe stores the returned `iio_dev` in shared state and the buffer layer calls `inv_icm42600_gyro_parse_fifo()`. Accel and gyro share `st->fifo.en`, watermarks, FIFO period, and the physical FIFO. The temperature channel delegates to the common temp helper. Debugfs register access is forwarded to the core debug function.

## Risks
Calibration bias bit packing shares offset registers between axes, so read-modify-write mistakes can corrupt neighboring offsets. ODR changes must update timestamp periods and watermarks while holding `st->lock`. FIFO parsing assumes packet decoding and `st->fifo.count` stay consistent. The timestamp chip initialization uses the accel ODR value, which is a coupling worth checking if defaults change.

## Test/build signals
Build coverage requires `CONFIG_INV_ICM42600` with IIO buffer and timestamp support. Runtime signals include readable `in_anglvel_*_raw`, valid scale/frequency availability lists, successful bias round trips, non-overflowing FIFO capture with gyro+temp scan mask, and correct behavior when raw reads are attempted while buffered mode owns the device.
