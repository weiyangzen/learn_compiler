# Research: sources/linux/include/linux/hid-sensor-ids.h

## Purpose
This header is a constants catalog for HID sensor usage IDs, unit codes, property selectors, power/report state enumerations, and custom sensor fields.

## Important APIs/Data Structures
There are no functions or structures. Important definitions include physical sensor usage IDs for accelerometer, ALS, proximity, pressure, temperature, humidity, gyro, compass, orientation, and time; data-field IDs; unit IDs; common property IDs; and `HID_USAGE_SENSOR_DATA_FIELD_CUSTOM_VALUE(x)`.

## Control Flow
Control flow is table-driven in consumers: drivers compare HID usage IDs from parsed descriptors against these constants to select channels, attributes, and conversion rules.

## Dependencies
The header has no external includes and only requires preprocessor support.

## Integration Points
It is included by `hid-sensor-hub.h` and sensor client drivers so that HID report descriptors can be mapped to IIO sensor semantics.

## Risks
A typo or wrong numeric value is ABI/protocol significant. Existing names include historical spellings such as `PROY_POWER_STATE` and `FIELE_TIME`, so cleanup could break users that reference those macros.

## Test/Build Signals
Build all HID sensor clients. Runtime signals include successful matching of descriptor usages to expected IIO channels and correct exposure of sensor properties such as report interval, power state, and latency.
