# Research: sources/linux/drivers/macintosh/ams/ams-input.c

## Purpose
This file exposes the Apple Motion Sensor as an optional polled input device, effectively a joystick-like accelerometer interface.

## Important APIs/Data Structures
Module parameters are `joystick` and `invert`. `ams_input_mutex` serializes enable/disable. `ams_input_enable()` allocates and registers an `input_dev`, while `ams_idev_poll()` reports calibrated ABS_X, ABS_Y, and ABS_Z values.

## Control Flow
`ams_input_init()` optionally enables the input device at module load and creates the `joystick` sysfs attribute. Writing `joystick=1` calibrates current readings as zero, allocates an input device named `Apple Motion Sensor`, sets absolute axis ranges, configures polling at 25 ms, and registers it. Writing `joystick=0` unregisters it. Polling reads oriented sensor values through `ams_sensors()`, subtracts calibration, optionally inverts X/Y, reports axes, and syncs input.

## Dependencies
It depends on the AMS core global state, Linux input polling APIs, sysfs device attributes, module parameters, mutexes, and backend sensor callbacks.

## Integration Points
`ams-core.c` calls `ams_input_init()` during sensor attach and `ams_input_exit()` during detach. Userspace controls the input device through the AMS platform device's `joystick` attribute and reads events from the input subsystem.

## Risks
Calibration occurs at enable time and assumes the machine is stationary. The `invert` parameter is global and affects X/Y only. Enable/disable is serialized by `ams_input_mutex`, but sensor reads also need `ams_info.lock` to coordinate backend access.

## Test/Build Signals
Build is part of `CONFIG_SENSORS_AMS`. Runtime signals include the `joystick` sysfs attribute, optional input device registration, ABS axis events every polling interval, and clean unregister on disable or detach.
