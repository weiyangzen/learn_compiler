# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int3400_thermal.c

## Purpose
This is the INT3400 ACPI thermal master driver. It exposes supported thermal policy UUIDs, registers a fake-temperature thermal zone, exports ACPI relationship tables, handles ACPI notifications, and provides sysfs controls for OS policy negotiation.

## Important APIs/Data Structures
`struct int3400_thermal_priv` stores the ACPI device, platform device, thermal zone, ART/TRT counts, UUID bitmap, current UUID, OS UUID mask, production mode, data vault, and ODVP attributes. Thermal ops implement fake `get_temp` and `change_mode`. Sysfs groups expose `uuids`, `imok`, `production_mode`, data vault, and ODVP entries.

## Control Flow
Probe allocates private data, reads supported UUIDs via `IDSP`, parses ART/TRT, registers a tripless thermal zone, registers the ACPI thermal relationship misc device, creates sysfs groups, optionally installs IMOK and production-mode files, installs an ACPI notify handler, and evaluates ODVP. UUID writes run `_OSC` to enable a selected policy or OS UUID mask. Notifications translate ACPI events into thermal uevents and refresh ODVP when needed. Remove reverses notify, sysfs, misc-device, and thermal-zone setup.

## Dependencies
It depends on ACPI methods and notifications, thermal framework, platform devices, sysfs attributes, GUID parsing, and `acpi_thermal_rel.h`.

## Integration Points
It binds ACPI HID `INT3400`. It coordinates with `acpi_thermal_rel.c`, user-space policy daemons, thermal netlink/uevents, and sibling INT340x devices described by ART/TRT.

## Risks
Firmware method availability varies widely; optional methods must stay optional. UUID negotiation through `_OSC` can fail or expose only a subset of policies. The thermal zone uses a fake 20 C temperature, so its role is event/control, not sensing.

## Test/Build Signals
Build with `CONFIG_INT340X_THERMAL` and `CONFIG_ACPI_THERMAL_REL`. Runtime signals include an `INT3400 Thermal` zone, `/dev/acpi_thermal_rel` when relationship export succeeds, populated `uuids` sysfs entries, and uevents on ACPI notification codes `0x83`, `0x88`, and `0xA0`.
