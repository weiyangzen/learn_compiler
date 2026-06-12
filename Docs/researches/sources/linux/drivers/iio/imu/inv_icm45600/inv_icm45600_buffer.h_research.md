# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.h

## Purpose
This header defines the shared FIFO state, FIFO sensor packet format, sensor bit masks, validity helper, buffer setup ops export, and FIFO helper prototypes for the ICM-456xx driver.

## Important APIs/data structures
- `struct inv_icm45600_fifo` stores FIFO reference count, enabled sensor bits, period, requested/effective watermarks, sample counters, byte count, and data buffer pointer.
- `struct inv_icm45600_fifo_sensor_data` stores little-endian X/Y/Z samples.
- `INV_ICM45600_SENSOR_GYRO`, `ACCEL`, and `TEMP` are FIFO/sensor masks.
- `inv_icm45600_fifo_is_data_valid()` rejects all-axis invalid sentinel packets.
- Prototypes expose FIFO decode, init, enable, watermark, read, parse, and flush helpers.

## Control flow
The header has only inline validity logic. Runtime code embeds `struct inv_icm45600_fifo` inside driver state, fills it during core probe/buffer init, and sensor/buffer files coordinate through the declared helpers.

## Dependencies
It includes Linux bit, limit, type, byteorder, and IIO headers. It forward-declares `struct inv_icm45600_state` to keep the buffer API independent of the full core header.

## Integration points
`inv_icm45600.h` includes this header for state layout. `inv_icm45600_buffer.c` implements the API, and accel/gyro files use the buffer ops and helper functions for scan-mode and FIFO parsing.

## Risks
The invalid-data helper treats a packet as valid if any axis differs from `S16_MIN`; changing hardware sentinel rules would require updating this contract. The FIFO data buffer is externally allocated, so users must allocate enough storage for the configured FIFO depth before reads.

## Test/build signals
Build signals include all ICM45600 source files agreeing on FIFO types and prototypes. Runtime signals include correct invalid sample filtering, sample counters matching pushed buffers, and no type/endianness mismatch between decoded FIFO packets and IIO scan data.
