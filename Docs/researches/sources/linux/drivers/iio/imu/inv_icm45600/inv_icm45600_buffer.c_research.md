# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.c

## Purpose
This file manages the shared hardware FIFO for ICM-456xx accel and gyro IIO devices. It decodes FIFO packets, controls FIFO enable/state transitions, computes shared watermarks, reads FIFO bytes, dispatches parsing to each sensor, and handles hardware FIFO flushes.

## Important APIs/data structures
- `inv_icm45600_fifo_decode_packet()` interprets one-sensor and two-sensor FIFO packet headers.
- `inv_icm45600_buffer_ops` provides IIO buffer preenable, postenable, predisable, and postdisable callbacks.
- `inv_icm45600_buffer_set_fifo_en()`, `update_fifo_period()`, and `update_watermark()` maintain shared FIFO state.
- `inv_icm45600_buffer_fifo_read()`, `fifo_parse()`, and `hwfifo_flush()` implement IRQ and explicit flush paths.
- `struct inv_icm45600_fifo_1sensor_packet` and `2sensors_packet` model packed FIFO records.

## Control flow
Buffer preenable resumes runtime PM and resets the requesting sensor timestamp. Postenable flushes FIFO, enables FIFO threshold/full interrupts, sets stream mode, enables FIFO interface writes, and increments the FIFO reference counter. Predisable reverses stream configuration only when the last user is leaving. Postdisable clears the sensor FIFO bit, zeroes its watermark, updates hardware watermark, powers that sensor off, sleeps for required stabilization/stop time, and autosuspends. IRQ and flush paths read FIFO count/data, count valid samples, update timestamp state, and call gyro/accel parse functions.

## Dependencies
It depends on `inv_icm45600.h`, `inv_icm45600_buffer.h`, regmap, runtime PM, IIO buffers, timestamp helpers, byteorder, bitfield, and min/max helpers.

## Integration points
Both accel and gyro IIO devices install these buffer ops. The core IRQ handler calls `fifo_read()` and `fifo_parse()`. Sensor files call watermark/FIFO enable helpers from `update_scan_mode()` and hwfifo callbacks.

## Risks
Watermark math assumes sensor ODR periods are multiples of each other and reserves processing headroom. Packet decoding currently returns empty for extended headers, so future FIFO formats need explicit support. Shared reference counting must stay balanced between two IIO devices. Bulk FIFO reads fall back to sample-by-sample reads when regmap cannot handle the request.

## Test/build signals
Runtime signals include balanced FIFO on/off transitions, threshold interrupts at expected latency, valid gyro/accel sample counts, correct hwfifo flush return values, no FIFO full warnings under normal load, and accurate timestamps after ODR changes and suspend/resume.
