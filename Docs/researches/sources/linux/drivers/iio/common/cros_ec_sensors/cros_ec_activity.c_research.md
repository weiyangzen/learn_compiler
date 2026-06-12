# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_activity.c

## Purpose
This platform driver exposes ChromeOS EC activity sensors as IIO proximity/activity event channels. It handles body detection and significant motion activities reported by the EC sensor hub.

## Important APIs/Data Structures
`struct cros_ec_sensors_state` embeds `cros_ec_sensors_core_state`, owns dynamically allocated channels, and records channel indexes for body detection and significant motion. IIO event specs define body-detect either-direction change events and significant-motion falling change events. Key hooks are raw proximity read, event config read/write, and `cros_ec_activity_push_data()`.

## Control Flow
Probe initializes the shared core as a physical device, lists EC-supported activities, allocates one channel per supported activity plus timestamp, and registers with `cros_ec_sensors_core_register()` using a push-data callback. Raw reads query current body-detection state; event config reads/writes list or set EC activity enable bits. Push data converts EC activity reports into IIO events.

## Dependencies
It depends on ChromeOS EC host commands, `cros_ec_sensors_core` exports, IIO event APIs, IIO trigger consumer headers, and platform device data from the EC sensorhub.

## Integration Points
The platform alias is `cros-ec-activity`. It integrates with the EC FIFO/push-data path through `cros_ec_sensors_core_register()` and uses limited ext-info from the core for IDs.

## Risks
Unsupported activity bits are warned and skipped, so channel count/indexing must remain consistent with supported activities. The capture callback should not normally run because advanced EC FIFO push is expected. Proximity semantics are inverted to report 0 m when near and 1 m when far.

## Test/Build Signals
Build requires `CONFIG_IIO_CROS_EC_ACTIVITY` and core. Runtime checks include listing activities, enabling/disabling event configs, reading proximity raw state, receiving IIO events for body/significant motion, and no unexpected software-trigger capture warnings.
