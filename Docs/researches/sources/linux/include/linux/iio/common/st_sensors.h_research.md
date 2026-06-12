# Research: sources/linux/include/linux/iio/common/st_sensors.h

## Purpose
This header defines the shared STMicroelectronics sensor library contract for accelerometer, gyroscope, magnetometer, and pressure IIO drivers.

## Important APIs/Data Structures
It provides channel-construction macros, constants for buffer size, axis indices, default registers, and supported names. Structures describe output data rates, power control, axis enable, full-scale settings, SPI mode, block data update, data alignment, data-ready IRQs, per-sensor settings, and runtime `st_sensor_data`. APIs cover trigger allocation/validation, sensor init, enable, axis enable, power, debugfs register access, ODR, data-ready IRQ, full-scale by gain, raw reads, settings lookup, ID verification, sysfs availability, device naming, and common probe functions per sensor class.

## Control Flow
Probe picks settings by device name, verifies WhoAmI, initializes power/ODR/full-scale/axis configuration, allocates triggers if enabled, and registers IIO channels. Runtime reads and buffers use regmap, data-ready IRQs, and the aligned buffer area.

## Dependencies
It includes I2C, SPI, IRQ, IIO, trigger, bitops, regulators, regmap, and ST sensors platform data.

## Integration Points
ST sensor class drivers and bus-specific I2C/SPI wrappers share this library for common register programming, channel metadata, trigger handling, and sysfs attributes.

## Risks
Register masks and supported-device settings must match each chip. ODR changes are protected by a mutex and should not race with buffer operation. IRQ polarity/open-drain and boot discard timing are board/hardware sensitive.

## Test/Build Signals
Build ST accel/gyro/magn/press drivers over I2C and SPI. Runtime signals include ID verification, enable/disable, ODR/scale sysfs, triggered buffers, data-ready IRQ, mount matrix, and debugfs register access.
