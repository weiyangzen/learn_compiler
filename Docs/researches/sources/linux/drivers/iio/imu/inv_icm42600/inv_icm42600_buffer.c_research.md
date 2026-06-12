# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.c

## Purpose
This file implements shared FIFO buffering for the InvenSense ICM-426xx driver. It decodes FIFO packets, configures FIFO enable bits and watermarks, coordinates IIO buffer lifecycle, reads hardware FIFO contents, and dispatches parsed data to gyro and accelerometer IIO devices.

## Important APIs/Data Structures
- FIFO packet header bits distinguish empty/message packets, accel data, gyro data, timestamp presence, and ODR changes.
- `struct inv_icm42600_fifo_1sensor_packet` and `struct inv_icm42600_fifo_2sensors_packet` describe packed FIFO formats.
- `inv_icm42600_fifo_decode_packet()` returns packet size and pointers to accel, gyro, temperature, timestamp, and ODR-change data.
- `inv_icm42600_buffer_set_fifo_en()` updates FIFO accel/gyro/temp enable bits and the cached `st->fifo.en`.
- `inv_icm42600_buffer_update_watermark()` computes a shared FIFO byte watermark from per-sensor watermark and ODR latency requirements.
- `inv_icm42600_buffer_ops` supplies IIO buffer pre/post enable and pre/post disable callbacks.
- `inv_icm42600_buffer_fifo_read()`, `inv_icm42600_buffer_fifo_parse()`, and `inv_icm42600_buffer_hwfifo_flush()` handle FIFO data movement and parsing.

## Control Flow
Buffer preenable runtime-resumes the device and resets the sensor timestamp helper. Postenable enables FIFO threshold interrupt, flushes FIFO, switches FIFO to streaming mode, performs a workaround read of FIFO count, and increments a shared FIFO-on reference count. Predisable decrements or disables FIFO streaming, flushes data, and disables the FIFO threshold interrupt. Postdisable disables the calling sensor's FIFO bit, clears its watermark, updates the shared watermark, powers off the sensor when possible, turns temperature off when FIFO is fully off, sleeps for required startup/stop delays, and releases runtime PM.

FIFO reads reset counters, read FIFO byte count, clamp to requested maximum, perform no-increment FIFO data read, decode packets to count valid gyro/accel samples, and store totals. Parsing applies timestamp interrupts to gyro and accel timestamp helpers and calls each sensor parser. Hardware FIFO flush uses current time as the interrupt timestamp and parses up to a requested sample count.

## Dependencies
- Depends on shared ICM42600 state and register definitions from `inv_icm42600.h`.
- Uses packet-data helpers declared in `inv_icm42600_buffer.h`.
- Calls `inv_icm42600_gyro_parse_fifo()` and `inv_icm42600_accel_parse_fifo()`.
- Uses regmap, runtime PM, mutexes, IIO buffer APIs, and InvenSense timestamp helpers.

## Integration Points
- Accel and gyro IIO devices install `inv_icm42600_buffer_ops`.
- Sensor `update_scan_mode()` callbacks enable FIFO bits before buffer postenable starts streaming.
- Core IRQ handler reads and parses FIFO when FIFO threshold interrupts fire.
- Hardware FIFO sysfs flush callbacks delegate to `inv_icm42600_buffer_hwfifo_flush()`.

## Risks
- Watermark computation assumes supported ODR periods are multiples of each other and explicitly excludes problematic 500 Hz behavior in the comment.
- FIFO packet decode returns 0 for empty FIFO messages; parse loops must stop cleanly on empty or invalid packets.
- Shared FIFO-on reference counting must match accel and gyro buffer lifecycle or streaming/PM state can become inconsistent.
- Watermark register writes temporarily disable threshold interrupts and must restore them when previously enabled.

## Test/Build Signals
- Build the shared ICM42600 module with accel and gyro parsers available.
- Runtime signals include buffer enable/disable for one or both sensors, FIFO threshold IRQs, no FIFO full data-loss warnings during normal operation, correct hwfifo watermark behavior, and samples pushed from both accel and gyro parsers with plausible timestamps.
