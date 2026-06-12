# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.c

## Purpose
This file is the shared INT340x ACPI thermal-zone implementation. It converts ACPI temperature methods and trip methods into Linux thermal-zone devices for participant drivers such as INT3402, INT3403, and processor thermal reporting.

## Important APIs/Data Structures
The exported APIs are `int340x_thermal_zone_add()`, `int340x_thermal_zone_remove()`, and `int340x_thermal_update_trips()`. It uses `struct int34x_thermal_zone`, thermal trips, `thermal_zone_device_register_with_trips()`, ACPI thermal helpers, `acpi_lpat_get_conversion_table()`, and LPAT conversion through `acpi_lpat_raw_to_temp()`.

## Control Flow
`int340x_thermal_zone_add()` allocates zone state, reads auxiliary passive trip count from `PATC`, allocates writable passive trip slots, reads standard ACPI critical/hot/passive/active trips, applies hysteresis from `GTSH`, obtains an LPAT table if present, registers the zone, and enables it. Temperature reads use a caller-supplied get-temp callback or `_TMP`; LPAT raw values are converted to millicelsius, otherwise ACPI deci-Kelvin values are converted. Trip writes call ACPI `PATn` for active/passive private trip indexes. Trip updates walk existing trips and refresh their temperatures from firmware.

## Dependencies
The implementation depends on ACPI thermal helpers, LPAT support, the thermal core, and Linux unit conversion helpers.

## Integration Points
Participant drivers own ACPI device discovery and notifications; this file owns the thermal-zone surface they expose. The processor thermal driver can override temperature reading with TCC/MSR logic while keeping the same trip infrastructure.

## Risks
`PATn` write support is limited to one-digit indexes. Auxiliary trip allocation depends on firmware `PATC` sanity. Trip arrays are copied during registration, so freeing local allocation after registration is intentional.

## Test/Build Signals
Build signals are successful exports in the `INT340X_THERMAL` namespace users. Runtime signals include zones named by ACPI BID, correct `_TMP`/LPAT temperature reporting, writable auxiliary trips, and trip refresh after firmware notifications.
