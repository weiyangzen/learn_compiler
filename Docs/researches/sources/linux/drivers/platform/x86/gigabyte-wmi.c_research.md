# Research: sources/linux/drivers/platform/x86/gigabyte-wmi.c

## Purpose
This WMI driver exposes up to six Gigabyte motherboard temperature sensors through hwmon.

## Important APIs/data structures
`enum gigabyte_wmi_commandtype` includes the temperature query command `0x125`. `struct gigabyte_wmi_args` carries one `u32` argument, used as the sensor index. `usable_sensors_mask` records which channels return nonzero temperatures.

## Control flow
Probe detects usable sensors by querying each channel from 0 to 5. Temperature queries call `wmidev_evaluate_method()`, require an integer response, treat zero as no sensor, cast the value to signed 8-bit Celsius, and return millidegrees. If at least one sensor is usable, probe registers a hwmon device with six possible temp inputs; the visibility callback hides unusable channels.

## Dependencies
It depends on the WMI bus, ACPI object evaluation, hwmon, and the Gigabyte WMI GUID `DEADBEEF-2001-0000-00A0-C90629100000`.

## Integration points
The hwmon device is named `gigabyte_wmi`; user space sees only channels marked visible by the detected sensor mask.

## Risks
`usable_sensors_mask` is global, so multiple WMI devices would share visibility state. The temperature format is assumed to be signed 8-bit even though firmware returns an integer object.

## Test/build signals
Runtime signals are at least one nonzero sensor during probe, visible `temp*_input` hwmon files, and `-ENODEV` with an informational log when no channels are usable.
