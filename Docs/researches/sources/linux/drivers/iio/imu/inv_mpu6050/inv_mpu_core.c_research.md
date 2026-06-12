# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_core.c

## Purpose
This file is the shared MPU6050-family IIO core. It defines chip register maps and defaults, power and sensor-engine control, raw and buffered IIO attributes, wake-on-motion events, channel/scan layouts, chip validation, probe, runtime/system PM, and debug register access.

## Important APIs/data structures
- `inv_mpu_core_probe()` is exported to I2C and SPI transports.
- `inv_mpu6050_switch_engine()` toggles accel, gyro, temp, magnetometer, and WoM engines.
- `inv_mpu6050_prepare_fifo()` configures FIFO capture for enabled scan masks.
- `mpu_info` is the IIO operations table for raw, writable, event, trigger, and debugfs access.
- `hw_info[]`, `reg_set_*`, and `chip_config_*` describe supported variants.
- Channel arrays and scan masks model 6-axis, 9-axis, gyro-only, and ICM20602 mandatory-temp layouts.

## Control flow
Probe allocates the IIO device/state, reads mount matrix, configures IRQ polarity, enables regulators, sets magnetometer orientation, validates WHOAMI, initializes chip config/timestamps/magnetometer, runs bus setup, enables runtime PM, selects channels/scan masks by chip type, installs triggered buffer/trigger when IRQ exists, and registers the IIO device. Raw reads claim direct mode, resume PM, enable needed engines, wait for valid samples, then read registers. Writes update scales or calibration bias while direct. PM paths save enabled sensors, disable FIFO/engines/regulators, optionally enter WoM low-power wake mode, and restore state on resume.

## Dependencies
It depends on `inv_mpu_iio.h`, `inv_mpu_magn.h`, regulator, regmap, IIO buffer/trigger/sysfs/event APIs, runtime PM, timestamp helpers, and bus callbacks supplied by transport modules.

## Integration points
I2C/SPI modules call this probe with transport-specific setup. Ring code uses `inv_mpu6050_prepare_fifo()` and FIFO state. Magnetometer and aux code are invoked during initialization and read paths. Trigger code supplies `inv_mpu6050_probe_trigger()`.

## Risks
The core supports many chip variants with different register maps, FIFO sizes, temp constants, and startup timings; wrong `chip_type` selection affects everything. Buffered capture requires IRQ; no IRQ means no trigger/buffer. WoM wake paths interact with suspend and IRQ wake state. Scale writes require direct mode to avoid live FIFO reconfiguration.

## Test/build signals
Build signals include transport modules resolving `inv_mpu_core_probe` and PM ops. Runtime signals include correct WHOAMI, IIO attributes/channels matching chip type, raw accel/gyro/temp/mag reads, scale/bias writes, triggered FIFO capture, WoM event configuration, and suspend/runtime PM recovery.
