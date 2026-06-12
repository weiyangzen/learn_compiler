# Research: sources/linux/drivers/firmware/arm_scmi/sensors.c

## Purpose
`sensors.c` implements the standard SCMI Sensor protocol. It discovers scalar and multi-axis sensors, update intervals, range/resolution metadata, config state, supports synchronous and asynchronous readings, and integrates trip-point and continuous-update notifications.

## Important APIs/Data Structures
`enum scmi_sensor_protocol_cmd` defines sensor description, trip/config/read, axis, intervals, config, continuous update, and extended-name commands.

`struct sensors_info` stores protocol-level capability flags, sensor count, max requests, optional register address/size, and the sensor descriptor array.

`struct scmi_sensor_info` and `struct scmi_sensor_axis_info` are public descriptor types populated by this file. They hold IDs, names, type/scale, async/update/timestamp flags, intervals, scalar/axis attributes, ranges, resolution, and axis descriptors.

Iterator callback groups parse update intervals, axis descriptors, axis extended names, and sensor descriptors.

`sensor_proto_ops` exposes count, info, trip-point config, reading, timestamped reading, and config get/set operations.

`sensor_protocol_events` advertises trip-point and sensor-update events.

## Control Flow
Initialization reads protocol attributes, checks optional notification commands, allocates the sensor array, and runs `SENSOR_DESCRIPTION_GET` through the iterator helper.

Each sensor descriptor parse extracts async support, trip-point count, update support, timestamp settings, extended attributes, type/scale, update intervals, extended names, scalar power/range/resolution, and optional axis descriptors. Axis discovery can perform a second pass for extended axis names.

Reading operations validate sensor IDs. Scalar `reading_get` requests async delayed response when the sensor advertises async support, otherwise reads immediate response. Timestamped reading handles scalar or multi-axis arrays and parses value/timestamp pairs.

Notification enablement dispatches to trip-point or continuous-update notify commands. Incoming notifications are converted to typed reports, with update reports sized by the sensor's effective axis count or one scalar reading.

## Dependencies
The file depends on `protocols.h`, `notify.h`, public SCMI sensor structures, kernel bitfield helpers, module support, and SCMI xfer/helper/event frameworks.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_SENSOR` with ops and events. Hardware-monitoring, IIO, thermal, or platform drivers can consume the sensor descriptors and reading/config APIs through the SCMI public handle.

## Risks
Firmware descriptor counts and variable-sized replies are complex; malformed counts can desynchronize iterator parsing. The file assumes version-irrelevant bitfields are zeroed by firmware. `scmi_sensor_config_get()` stores a 64-bit read into a 32-bit output using `get_unaligned_le64()`, which is suspicious and should be reviewed if behavior changes. Continuous update payload size is variable and report filling trusts the discovered axis count.

## Test/Build Signals
Build is through `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER(sensors, scmi_sensors)`. Runtime signals include "Sensor Version" debug logging, successful sensor descriptor iteration, readable scalar and timestamped values, update interval discovery, and notification reports for trip and update events. Useful negative tests include malformed segmented intervals, invalid sensor IDs, async response ID mismatch, and missing optional interval/name commands.
