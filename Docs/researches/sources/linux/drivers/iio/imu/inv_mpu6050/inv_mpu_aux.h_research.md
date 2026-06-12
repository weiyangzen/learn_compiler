# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.h

## Purpose
This header declares the MPU auxiliary I2C master helper API used by magnetometer support and includes the shared MPU state definition.

## Important APIs/data structures
- `inv_mpu_aux_init()` initializes the auxiliary master.
- `inv_mpu_aux_read()` reads bytes from an auxiliary I2C device address/register.
- `inv_mpu_aux_write()` writes one byte to an auxiliary I2C device.
- The API operates on `const struct inv_mpu6050_state *`.

## Control flow
The header has no executable control flow. Callers initialize the auxiliary bus once, then issue read/write transactions through the declared helpers.

## Dependencies
It includes `inv_mpu_iio.h`, which supplies `struct inv_mpu6050_state`, register definitions, and required integer/IIO context. The implementation depends on regmap and delay APIs.

## Integration points
`inv_mpu_magn.c` is the primary consumer. The declarations allow magnetometer code to stay separate from the low-level auxiliary transfer implementation.

## Risks
The API exposes raw I2C address and register operations without bus arbitration beyond the driver's lock discipline, so callers must coordinate with FIFO/master configuration. The read size limit is enforced in the implementation, not visible in the prototype.

## Test/build signals
Build signals are successful compilation of aux and magnetometer objects against the prototypes. Runtime signals include successful magnetometer initialization and no unresolved symbol/link errors in the common `inv-mpu6050` module.
