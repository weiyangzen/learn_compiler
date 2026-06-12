# Research: sources/linux/drivers/macintosh/ams/ams-core.c

## Purpose
This is the common Apple Motion Sensor core. It selects an I2C or PMU backend, exposes current acceleration through sysfs, handles freefall/shock interrupts, and attaches the optional input joystick interface.

## Important APIs/Data Structures
The global `struct ams ams_info` holds all shared state and backend callbacks. `ams_sensors()` applies orientation and axis inversion to backend raw readings. `ams_sensor_attach()` creates the platform device, sysfs `current` attribute, PMF interrupt clients, and input layer support. `ams_sensor_detach()` tears those down.

## Control Flow
`ams_init()` initializes locks/work and probes the device tree first for an I2C `accelerometer` node, then for a PMU `sms` node. Backend init fills `ams_info` callbacks and calls `ams_sensor_attach()`. Interrupt handlers only mark pending freefall/shock bits and schedule `ams_worker()`, which logs optional messages, clears interrupt bits through the backend, and runs under the main lock. Exit calls the selected backend's `exit()` method.

## Dependencies
It depends on OF device-tree lookup, OF platform device creation, PMF interrupt clients, workqueues, locking, sysfs device attributes, and backend callbacks supplied by `ams-i2c.c` or `ams-pmu.c`.

## Integration Points
Backends provide `get_xyz`, `get_vendor`, `clear_irq`, and `exit` callbacks. `ams-input.c` provides `ams_input_init()` and `ams_input_exit()`. Userspace reads current sensor values from the created `current` sysfs attribute.

## Risks
There is only one global `ams_info`, so multiple sensors are unsupported. `ams_sensor_attach()` assumes the `orientation` property has at least two `u32` values. Interrupt client registration and platform-device creation must unwind in the right order. Backend exit must disable interrupts before final detach completion to avoid late work.

## Test/Build Signals
Build requires `CONFIG_SENSORS_AMS`. Runtime signals include detection of an I2C or PMU AMS node, an `ams` platform device, readable `current` sysfs values, optional joystick attribute, and cleared freefall/shock interrupts after events.
