# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.h

## Purpose
This header declares the MPU9x50 internal magnetometer API and provides the inline IIO scale helper for magnetometer channels.

## Important APIs/data structures
- `INV_MPU_MAGN_FREQ_HZ_MAX` caps magnetometer sampling at 50 Hz.
- `inv_mpu_magn_probe()` initializes supported magnetometers.
- `inv_mpu_magn_get_scale()` returns per-axis scale from `st->magn_raw_to_gauss`.
- `inv_mpu_magn_set_rate()`, `set_orient()`, and `read()` provide rate, orientation, and raw read operations.

## Control flow
Only the inline scale helper executes here: it sets integer part to zero, returns the channel-addressed micro scale factor, and reports `IIO_VAL_INT_PLUS_MICRO`. Other functions are implemented in `inv_mpu_magn.c`.

## Dependencies
It includes `<linux/kernel.h>` and `inv_mpu_iio.h`, relying on `struct inv_mpu6050_state` and IIO channel definitions.

## Integration points
The core raw-read path uses `inv_mpu_magn_get_scale()` for `IIO_MAGN` scale attributes and calls the declared functions during initialization, FIFO-rate changes, orientation setup, and direct reads.

## Risks
The scale helper indexes `magn_raw_to_gauss` by `chan->address`; magnetometer channel definitions must keep address values within three axes. The max frequency constant must match the magnetometer hardware modes configured by the implementation.

## Test/build signals
Build signals are successful compilation of core and magnetometer support with this API. Runtime signals include correct magnetometer scale attributes and frequency limiting when FIFO rate exceeds 50 Hz.
