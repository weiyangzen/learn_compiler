# Research: sources/linux/drivers/macintosh/ams/ams.h

## Purpose
This header defines the shared Apple Motion Sensor state, interrupt constants, and cross-file function prototypes used by the AMS core, input layer, and PMU/I2C backends.

## Important APIs/Data Structures
`enum ams_irq` defines freefall, shock, global, and all-interrupt masks. `struct ams` contains locks, OF/platform-device pointers, orientation data, workqueue state, backend callbacks, optional I2C client, input device state, bus type, and calibration values. It declares global `ams_info` and functions such as `ams_sensors()`, `ams_sensor_attach()`, `ams_sensor_detach()`, `ams_pmu_init()`, `ams_i2c_init()`, `ams_input_init()`, and `ams_input_exit()`.

## Control Flow
Backends fill callback fields in `ams_info` before calling common attach. The core and input files then use the callbacks under `ams_info.lock` to read sensors and clear interrupts. Detach and exit paths use the declared helpers to unwind common and backend-specific state.

## Dependencies
The header includes I2C, input, kthread, mutex, platform-device, spinlock, and type headers. Some fields are conditional on `CONFIG_SENSORS_AMS_I2C`.

## Integration Points
It is the contract between `ams-core.c`, `ams-input.c`, `ams-i2c.c`, and `ams-pmu.c`. It also reflects the single-device design through the global `ams_info`.

## Risks
The shared global state means backend code must serialize all hardware access with the documented locks. Callback pointers must be initialized before common code reads them. Conditional I2C fields require backend code and build configuration to remain aligned.

## Test/Build Signals
Successful AMS builds confirm all cross-file prototypes and conditional fields match. Runtime correctness is visible through common core using backend callbacks without NULL pointer faults and input/sysfs paths reading calibrated sensor data.
