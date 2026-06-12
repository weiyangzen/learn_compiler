# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-ddv.c

## Purpose
This WMI driver exposes Dell DDV firmware telemetry: fan and thermal sensors through hwmon, extra battery properties through ACPI battery hooks and power-supply extensions, and raw sensor buffers through debugfs.

## Important APIs/data structures
`enum dell_ddv_method` lists firmware methods for interface version, battery fields, fan information, and thermal information. `struct fan_sensor_entry` and `struct thermal_sensor_entry` describe packed sensor buffer records. `struct dell_wmi_ddv_sensors` caches ACPI package buffers for one second. `struct dell_wmi_ddv_data` stores the WMI device, sensor caches, battery hook, ePPID attribute, and translation cache.

## Control flow
Probe queries `DELL_DDV_INTERFACE_VERSION` and accepts versions 2-3 unless `force` is set. It initializes debugfs, optionally registers an ACPI battery hook, and optionally registers hwmon if usable sensor buffers exist. WMI helper functions validate ACPI object types before converting integer, buffer, or string replies. Sensor reads refresh cached buffers, check the firmware size/terminator format, then return RPM or millidegree values. Battery callbacks translate an ACPI battery to a Dell battery index by matching serial numbers, then expose health, temperature, manufacture date, and an `eppid` file.

## Dependencies
It depends on WMI, ACPI object parsing, hwmon, power_supply extension APIs, ACPI battery hooks, debugfs, mutexes, and unaligned little-endian access helpers.

## Integration points
The hwmon device is named `dell_ddv`; battery properties are attached as a power-supply extension named `dell-wmi-ddv`; debugfs files dump `fan_sensor_information` and `thermal_sensor_information`.

## Risks
Firmware versions outside 2-3 are rejected by default. Sensor buffers must have exact record packing and a `0xff` terminator. Battery serial matching handles decimal and hexadecimal strings, but absent batteries or duplicate serials can defeat translation.

## Test/build signals
Useful signals are successful version query, optional warnings instead of probe failure for battery/hwmon registration, visible hwmon channels for valid sensors, battery extension properties, and cache invalidation on resume.
