# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_lid_angle.c

## Purpose
This platform driver exposes the ChromeOS EC computed convertible lid angle as an IIO angle channel with optional buffered timestamped capture.

## Important APIs/Data Structures
`cros_ec_lid_angle_channels[]` defines one unsigned angle channel and one soft timestamp. `struct cros_ec_lid_angle_state` embeds the shared ChromeOS EC sensor core state. `cros_ec_sensors_read_lid_angle()` sends `MOTIONSENSE_CMD_LID_ANGLE` and returns the EC value.

## Control Flow
Probe allocates an IIO device, initializes the shared core as a non-physical device, assigns channels and read callback, sets up a triggered buffer using the common capture function, and registers through `cros_ec_sensors_core_register()`. Direct reads lock the core command mutex and call the lid-angle host command.

## Dependencies
It depends on ChromeOS EC motion-sense commands, IIO core/buffer/trigger helpers, and shared `cros_ec_sensors_core` exports.

## Integration Points
The platform ID is `cros-ec-lid-angle`. It uses the common capture and register helpers but no EC FIFO push callback.

## Risks
The driver assumes the EC can calculate lid angle and that the platform device is only created in that case. Failed host commands produce warnings and read errors. Units and scaling are raw angle values from EC without extra conversion in this file.

## Test/Build Signals
Build requires `CONFIG_IIO_CROS_EC_SENSORS_LID_ANGLE` and the core. Runtime signals include successful platform probe, raw angle reads, buffer capture through software trigger, and clean behavior when `MOTIONSENSE_CMD_LID_ANGLE` is unavailable.
