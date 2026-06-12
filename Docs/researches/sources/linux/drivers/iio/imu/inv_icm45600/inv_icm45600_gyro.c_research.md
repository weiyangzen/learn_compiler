# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_gyro.c

## Purpose
This file implements the ICM-456xx gyroscope IIO device. It exposes angular velocity channels, shared temperature, scale and sampling frequency controls, calibration bias, scan masks, hardware FIFO watermarks, FIFO flushing, and FIFO parsing.

## Important APIs/data structures
- `inv_icm45600_gyro_init()` creates and registers the gyro IIO device.
- `inv_icm45600_gyro_read_raw()`, `write_raw()`, `read_avail()`, and `write_raw_get_fmt()` implement the userspace ABI.
- `inv_icm45600_gyro_update_scan_mode()` enables gyro/temp FIFO data.
- `inv_icm45600_gyro_parse_fifo()` extracts valid gyro records from shared FIFO data.
- `inv_icm45600_gyro_scale` and `inv_icm45686_gyro_scale` are exported for chip info.

## Control flow
Init chooses chip-specific scale data, initializes timestamp state, wires IIO info/channels/scan masks, installs shared buffer ops, allocates a kfifo buffer, and registers the device. Direct raw reads resume PM, enable low-noise/low-power gyro mode as needed, sleep for startup, read one little-endian axis register, and reject invalid sentinel data. Scale and ODR writes validate requested values and program core configuration; ODR writes update timestamp periods and shared FIFO watermarking. FIFO parsing iterates packet data, skips non-gyro or invalid entries, handles ODR markers, converts FIFO temp, and pushes timestamped samples.

## Dependencies
It depends on `inv_icm45600.h` for registers, temp helper, config setters, chip state, ODR conversion, and exported scale symbols; and `inv_icm45600_buffer.h` for FIFO helpers and buffer ops. Kernel dependencies include IIO buffers, kfifo, runtime PM, regmap, mutexes, and timestamp helpers.

## Integration points
Core stores this device in `st->indio_gyro`, and the shared buffer layer dispatches FIFO parsing to it. It shares the physical FIFO, interrupt timestamps, watermarks, and runtime PM state with the accelerometer IIO device.

## Risks
Gyro calibration uses 14-bit signed indirect registers and rad/s conversion math, so range and sign handling are sensitive. ODR and mode rules force low-power/low-noise choices based on ODR, which can surprise callers if enums change. Buffered and direct paths must be kept mutually exclusive for scale and bias writes.

## Test/build signals
Runtime validation includes `in_anglvel_*_raw`, scale/frequency availability, calibration bias range, FIFO gyro+temp capture, hardware FIFO flush counts, correct timestamp continuity across ODR changes, and clean suspend/resume during buffered capture.
