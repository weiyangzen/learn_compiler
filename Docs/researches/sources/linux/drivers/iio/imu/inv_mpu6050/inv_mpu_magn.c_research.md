# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.c

## Purpose
This file implements internal AKM magnetometer support for MPU9150/MPU9250/MPU9255 devices through the MPU auxiliary I2C master.

## Important APIs/data structures
- `inv_mpu_magn_probe()` initializes and configures the magnetometer path.
- `inv_mpu_magn_set_rate()` limits magnetometer sampling frequency relative to FIFO rate.
- `inv_mpu_magn_set_orient()` derives magnetometer mount matrix from the main sensor orientation.
- `inv_mpu_magn_read()` reads one magnetometer axis from external sensor data registers.
- `inv_magn_init()` checks WIA, performs reset/fuse reads, and computes raw-to-Gauss scale factors.

## Control flow
Probe no-ops for unsupported chips. For supported chips it initializes the aux master, validates magnetometer WHOAMI, resets MPU925x magnetometers, enters fuse mode, reads ASA calibration, returns to power-down, computes per-axis scale, then configures SLV0 for recurring data reads and SLV1 for single-measurement triggers. Read checks master NACK status, selects the axis offset in `EXT_SENS_DATA`, reads big-endian data, and returns an IIO integer.

## Dependencies
It depends on `inv_mpu_aux.h` for auxiliary transfers, `inv_mpu_iio.h` for state/register definitions, and `inv_mpu_magn.h` for public prototypes and max frequency.

## Integration points
Core initialization calls `inv_mpu_magn_set_orient()` and `inv_mpu_magn_probe()`. Core raw reads delegate magnetometer channels to `inv_mpu_magn_read()` and scale queries to the inline helper in the header. FIFO preparation can include magnetometer bytes configured here.

## Risks
Auxiliary bus use conflicts with exposing an external i2c-gate; the I2C transport may disable internal magnetometer support. Orientation manipulation allocates strings for negated Z terms and must preserve valid mount-matrix entries. Magnetometer frequency is capped at 50 Hz, so higher FIFO rates duplicate data.

## Test/build signals
Runtime signals include successful WIA read, nonzero ASA-derived scale values, readable `in_magn_*_raw`, correct mount matrix for magnetometer channels, and no SLV0/SLV1 NACK during reads.
