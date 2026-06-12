# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int3402_thermal.c

## Purpose
This platform driver exposes ACPI `INT3402` memory temperature reporting devices as Linux thermal zones. It is a narrow participant driver: it verifies the ACPI device has `_TMP`, registers a common INT340x thermal zone, and forwards firmware notifications into the thermal core.

## Important APIs/Data Structures
`struct int3402_thermal_data` stores the ACPI handle and the `struct int34x_thermal_zone *` returned by `int340x_thermal_zone_add()`. The key APIs are `ACPI_COMPANION()`, `acpi_has_method()`, `acpi_install_notify_handler()`, `int340x_thermal_zone_add()`, `int340x_thermal_zone_device_update()`, and `int340x_thermal_zone_remove()`.

## Control Flow
Probe rejects devices without an ACPI companion or `_TMP`, allocates driver data, registers the common thermal zone, installs `int3402_notify()`, and saves driver data. Notify ignores performance-change events but converts event `0x90` into `THERMAL_TRIP_VIOLATED`. Remove unregisters the ACPI notify handler and removes the thermal zone.

## Dependencies
The file depends on ACPI thermal methods and the local INT340x thermal-zone helper. It also depends on the platform bus and Linux thermal core.

## Integration Points
The driver binds through ACPI HID `INT3402`. Its thermal-zone behavior is implemented by `int340x_thermal_zone.c`, so trip parsing, `_TMP` conversion, LPAT handling, and thermal-zone registration are shared with other INT340x participants.

## Risks
Notification handling assumes `platform_set_drvdata()` was reached before remove. Probe cleanup is explicit for notify install failure. If firmware sends performance-change events that require action, this driver currently ignores them.

## Test/Build Signals
Build coverage requires this file and `int340x_thermal_zone.c` to compile together with ACPI and thermal support. Runtime signals are creation of an `INT3402` thermal zone, successful reads through `_TMP`, and zone updates after ACPI event `0x90`.
