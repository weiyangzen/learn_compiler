# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.h

## Purpose
This header defines the reusable IIO temperature channel macro and declares the shared raw-read helper for ICM-426xx sensor devices.

## Important APIs/data structures
- `INV_ICM42600_TEMP_CHAN(_index)` expands to an `IIO_TEMP` channel with raw, offset, and scale attributes.
- `inv_icm42600_temp_read_raw()` is the public helper implemented by `inv_icm42600_temp.c`.
- The macro sets a signed 16-bit scan type with 16 storage bits for buffered temperature data.

## Control flow
The header has no executable control flow. Sensor files include it, add the macro to their channel arrays at a family-specific scan index, and route `IIO_TEMP` `read_raw()` requests to the declared helper.

## Dependencies
It includes `<linux/iio/iio.h>` for `struct iio_chan_spec`, IIO channel constants, and `BIT()`. The implementation depends on the surrounding ICM42600 core state and register helpers, but this header intentionally exposes only the channel shape and function prototype.

## Integration points
The gyro and accel IIO devices use the macro so their buffered scan layout includes a temperature sample alongside motion data. Userspace sees the same temperature ABI regardless of whether it accessed the gyro or accel IIO device.

## Risks
The scan index is caller-supplied, so each sensor file must keep channel order, scan masks, and buffer structs synchronized. The macro does not specify endianness, so it relies on default IIO handling and the associated buffer code to interpret temperature samples consistently.

## Test/build signals
Build signals are successful compilation of sensor channel arrays using `INV_ICM42600_TEMP_CHAN`. Runtime signals are presence of `in_temp_raw`, `in_temp_offset`, and `in_temp_scale` attributes and correctly aligned temperature data in enabled scan masks.
