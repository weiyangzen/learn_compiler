# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_accel.c

## Purpose
This file implements the ICM-456xx accelerometer IIO device. It exposes accel channels, shared temperature, scale/ODR controls, calibration bias, scan masks, FIFO watermarks, FIFO flushing, and FIFO packet parsing.

## Important APIs/data structures
- `inv_icm45600_accel_init()` allocates and registers the accel `iio_dev`.
- `inv_icm45600_accel_read_raw()`, `write_raw()`, `read_avail()`, and `write_raw_get_fmt()` implement IIO attributes.
- `inv_icm45600_accel_update_scan_mode()` enables accel/temp FIFO participation.
- `inv_icm45600_accel_parse_fifo()` filters accel samples from shared FIFO packets.
- `inv_icm45600_accel_scale` and `inv_icm45686_accel_scale` are exported chip-specific scale tables.

## Control flow
Init creates a `-accel` IIO device, assigns chip-specific scales from `chip_info`, initializes timestamp interpolation, sets channels, scan masks, buffer ops, kfifo backing, and registers the device. Direct reads resume PM, enable accel mode, sleep for startup if needed, read one little-endian raw axis, and reject invalid data. Writes validate requested scale/ODR/bias, update timestamp periods on ODR changes, and call core config setters. FIFO parsing walks `st->fifo.data`, decodes packets, skips missing or invalid accel data, applies ODR markers, converts FIFO temperature, and pushes buffered samples.

## Dependencies
It depends on `inv_icm45600.h` for state, registers, temp helper, config setters, scale exports, and ODR conversion; and `inv_icm45600_buffer.h` for FIFO packet definitions and buffer ops. It also uses IIO buffers, kfifo setup, runtime PM, mutexes, regmap, and timestamp helpers.

## Integration points
The core probe stores this IIO device in `st->indio_accel`. Buffer code calls `inv_icm45600_accel_parse_fifo()` after IRQ-side FIFO reads. Accel and gyro share physical FIFO enable bits, effective watermarks, PM state, and timestamps captured by the top-half IRQ handler.

## Risks
Offset conversion and writes use 14-bit signed indirect registers; range checks and sign extension must remain correct. ODR changes affect shared FIFO period and watermarks. Direct reads and scale/bias writes must be blocked during buffered capture via IIO direct-claim rules.

## Test/build signals
Build signals include exported accel scale tables resolving for core chip info. Runtime signals include working `in_accel_*_raw`, scale/frequency lists, calibration bias range, FIFO buffered accel+temp capture, hardware FIFO flush count, and sane behavior across runtime suspend/resume.
