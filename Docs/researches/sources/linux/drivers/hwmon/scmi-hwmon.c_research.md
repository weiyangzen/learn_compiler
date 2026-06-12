# Research: sources/linux/drivers/hwmon/scmi-hwmon.c

## Purpose
This SCMI driver exposes SCMI sensor protocol readings as hwmon channels and registers temperature sensors with the thermal framework when matching thermal zones exist.

## Important APIs/Data Structures
- `struct scmi_sensors` stores the protocol handle and per-hwmon-type arrays of `scmi_sensor_info` pointers.
- `struct scmi_thermal_sensor` stores one SCMI sensor for thermal-zone callbacks.
- `scmi_hwmon_scale()` converts SCMI sensor scale/type into hwmon units.
- `scmi_types[]` maps SCMI sensor classes to hwmon sensor types.
- Dynamic `hwmon_channel_info` arrays are allocated based on discovered sensor counts.

## Control Flow
Probe obtains the SCMI sensor protocol, counts sensors, makes a first pass to count supported sensor types, allocates hwmon channel metadata and sensor-pointer arrays, then makes a reverse pass to populate those arrays. It registers a hwmon device named `scmi_sensors`. For each temperature sensor, it enables the sensor via SCMI config and attempts thermal-zone registration, warning for misconfiguration and ignoring sensors not present in thermal zones.

## Dependencies
The file depends on SCMI protocol support, hwmon, sysfs attribute definitions through hwmon metadata, thermal framework, allocation helpers, and SCMI device-driver registration.

## Integration Points
It binds to SCMI protocol sensor devices through `SCMI_PROTOCOL_SENSOR`. Hwmon callbacks call `sensor_ops->reading_get()`. Thermal callbacks reuse the same scaled reading function. Firmware thermal-zone IDs correspond to SCMI sensor IDs.

## Risks
`sensor_ops` is a file-scope pointer, so multiple instances rely on the currently assigned protocol ops being equivalent. Scale values with absolute magnitude above 19 are rejected to avoid huge powers of ten. Temperature sensor config uses loop index `i` in `config_set()`, which relies on temperature-array ordering matching sensor ID expectations.

## Test/Build Signals
Build should include SCMI, hwmon, and optional thermal support. Runtime tests should cover no sensors, unsupported sensor classes, scaling for temperature/voltage/current/power/energy, large scale rejection, thermal-zone absent versus misconfigured cases, and SCMI read/config errors.
