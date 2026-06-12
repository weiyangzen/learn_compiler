# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int3403_thermal.c

## Purpose
This ACPI platform driver supports `INT3403` and several `INTC` thermal participant IDs. It handles either a temperature sensor participant or charger/battery cooling-device participants, depending on firmware methods and `PTYP`.

## Important APIs/Data Structures
`struct int3403_priv` is the shared per-device state with the ACPI device, platform device, participant type, and type-specific private object. Sensor mode uses `struct int3403_sensor` and the INT340x zone helper. Cooling mode uses `struct int3403_cdev`, `thermal_cooling_device_register()`, `PPSS`, `PPPC`, and `SPPC`. Events include performance changed `0x80`, trip changed `0x81`, and thermal event `0x90`.

## Control Flow
Probe allocates `int3403_priv`, resolves the ACPI companion, and classifies the device as a sensor if `_TMP` evaluates, otherwise by `PTYP`. Sensor add registers an INT340x thermal zone and installs `int3403_notify()`. Charger and battery add read `PPSS` to derive `max_state`, then register a cooling device with get/set callbacks backed by `PPPC` and `SPPC`. Remove dispatches to the matching cleanup path.

## Dependencies
The driver depends on ACPI methods `_TMP`, `PTYP`, `PPSS`, `PPPC`, and `SPPC`, plus the common INT340x thermal-zone helper and the thermal cooling-device core.

## Integration Points
Sensor participants integrate as thermal zones; charger and battery participants integrate as thermal cooling devices usable by thermal governors. ACPI notification `0x81` triggers `int340x_thermal_update_trips()` and a thermal core trip-change update.

## Risks
Cooling-device `max_state` is derived from package count without validating element integer types beyond package shape. Notification support is not implemented for cooling devices. Unsupported `PTYP` values fail probe.

## Test/Build Signals
Compile coverage needs ACPI, platform, and thermal cooling APIs. Runtime signals include thermal zones for sensor-type devices, cooling devices named by the ACPI BID for charger/battery types, and trip refresh after event `0x81`.
