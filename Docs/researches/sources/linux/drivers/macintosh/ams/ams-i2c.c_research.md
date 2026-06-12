# Research: sources/linux/drivers/macintosh/ams/ams-i2c.c

## Purpose
This file implements the I2C transport backend for the Apple Motion Sensor.

## Important APIs/Data Structures
It defines AMS register constants, `enum ams_i2c_cmd`, an I2C ID table for `MAC,accelerometer_1`, and `struct i2c_driver ams_i2c_driver`. Backend callbacks include `ams_i2c_get_xyz()`, `ams_i2c_get_vendor()`, and `ams_i2c_clear_irq()`.

## Control Flow
`ams_i2c_init()` fills `ams_info` backend callbacks, sets bus type `BUS_I2C`, records the OF node, and registers the I2C driver. Probe rejects multiple devices, resets and starts the sensor, validates device and firmware versions, disables interrupts, calls `ams_sensor_attach()`, writes default sensitivity/control registers, clears interrupts, marks the device present, and enables interrupts. Remove detaches common state, disables/clears interrupts, and clears `has_device`.

## Dependencies
It depends on I2C SMBus byte operations, AMS common core state, device-tree matched I2C client creation, sleeps/timeouts for command completion, and input/core attachment from `ams-core.c`.

## Integration Points
`ams-core.c` calls `ams_i2c_init()` when it finds a compatible accelerometer node. The backend supplies raw axis reads and interrupt clearing to the common core and input polling path.

## Risks
Version checks are strict (`1.52` device and `0.1` firmware), so compatible variants with different version values would be rejected. SMBus read failures are returned as negative `s32` but stored into `u8` or `s8` in several paths, which can blur error reporting after probe. Interrupt enable/disable is register-bit based and must match hardware semantics.

## Test/Build Signals
Build requires `CONFIG_SENSORS_AMS_I2C`. Runtime signals include I2C driver binding, log message for I2C-based motion sensor detection, readable XYZ values, interrupt clear behavior, and clean detach on driver remove.
