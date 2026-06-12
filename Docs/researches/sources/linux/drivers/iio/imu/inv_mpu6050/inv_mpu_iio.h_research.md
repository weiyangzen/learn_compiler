# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_iio.h

## Purpose
This header is the shared MPU6050-family driver contract. It defines chip enums, cached configuration, hardware/register maps, driver state, register and bit constants, scan indexes, filter/scale enums, FIFO-rate macros, and exported core/trigger/FIFO/ACPI APIs.

## Important APIs/data structures
- `enum inv_devices` lists all supported MPU, ICM, and IAM variants.
- `struct inv_mpu6050_reg_map`, `chip_config`, `hw`, and `state` describe hardware layout, cached state, and runtime resources.
- Sensor masks represent accel, gyro, temp, magnetometer, and wake-on-motion.
- Register macros cover offsets, FIFO, auxiliary I2C master, interrupts, power, raw data, WOM, and WHOAMI values.
- Prototypes expose FIFO IRQ, trigger probe, FIFO preparation, engine switching, ACPI mux client helpers, core probe, and PM ops.

## Control flow
The header has no runtime flow. All MPU6050 source files include it to share the same state layout, register map, and public function signatures.

## Dependencies
It includes I2C, I2C mux, mutex, platform data, regmap, and multiple IIO headers for buffers, kfifo, triggers, triggered buffers, trigger consumers, and sysfs.

## Integration points
Core, ring, trigger, aux, magnetometer, I2C, SPI, and ACPI code all depend on this header. It also bridges legacy platform data with firmware mount-matrix based orientation.

## Risks
The header is large and hardware-facing; incorrect register constants or enum ordering can break multiple chips. `struct inv_mpu6050_state` couples transport, core, magnetometer, FIFO, and PM state, so changes have broad blast radius. FIFO-rate macros assume a 1 kHz internal frequency.

## Test/build signals
Build signals include all common and transport objects compiling with consistent prototypes. Runtime validation includes correct chip-specific channel layout, FIFO sizing, temp constants, engine masks, aux bus behavior, and PM restoration.
