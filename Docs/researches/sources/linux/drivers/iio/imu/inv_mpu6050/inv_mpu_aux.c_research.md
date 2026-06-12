# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.c

## Purpose
This file implements synchronous transactions over the MPU chip's embedded auxiliary I2C master, used primarily to probe and control internal AKM magnetometers.

## Important APIs/data structures
- `inv_mpu_aux_init()` configures the auxiliary I2C master clock and delay behavior.
- `inv_mpu_aux_read()` sets up SLV0 read control, performs a transfer, and reads `EXT_SENS_DATA`.
- `inv_mpu_aux_write()` sets up SLV0 write control and performs a one-byte transfer.
- `inv_mpu_i2c_master_xfer()` is the internal transfer sequencer.

## Control flow
Transfers temporarily program the sample-rate divider for 50 Hz, enable `I2C_MST_EN`, wait one period plus margin, disable the master, restore the normal divider, disable SLV0, then check the I2C master status for NACK. Read/write wrappers program SLV0 address/register/control registers before invoking this sequencer. Init programs master clock, SLV4 delay, and delay-control bits; MPU9150 may also set a level-shifter vendor bit.

## Dependencies
It depends on regmap, delays, `inv_mpu_aux.h`, and `inv_mpu_iio.h` register/bit definitions and cached chip config.

## Integration points
`inv_mpu_magn.c` uses these helpers to initialize the magnetometer, read fuse calibration, and configure recurring master transactions. Core initialization calls magnetometer probe, which calls aux initialization for supported chips.

## Risks
The transfer path temporarily changes the sample-rate divider and user-control register; error paths must restore both or normal FIFO timing can break. Reads are limited to 15 bytes by hardware control field size. Only SLV0 is assumed for ad hoc transfers.

## Test/build signals
Runtime signals include successful magnetometer WHOAMI reads, no SLV0/SLV1 NACK status, restored sample rate after aux transactions, and correct behavior on MPU9150 level-shifter platforms.
