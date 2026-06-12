# Research: sources/linux/drivers/platform/x86/acerhdf.c

## Purpose
`acerhdf.c` is a DMI-gated Acer/Gateway/Packard Bell thermal and fan driver for older Aspire One-class systems. It reads EC temperature/fan registers, exposes a thermal zone, and optionally lets the kernel bang-bang thermal governor switch the fan between off and BIOS auto modes.

## Important APIs/Data Structures
Key data structures are `struct bios_settings`, which maps DMI vendor/product/BIOS strings to EC register addresses and fan commands, and `struct ctrl_settings`, which holds the selected runtime copy. The driver registers `thermal_zone_device_ops`, `thermal_cooling_device_ops`, a platform driver/device pair, and module parameters for `kernelmode`, `fanon`, `fanoff`, `interval`, DMI force overrides, verbosity, and supported-model listing.

## Control Flow
Module init validates DMI data against `bios_tbl`, copies the matched register map, registers a dummy platform device, and registers a cooling device plus thermal zone. Thermal callbacks read EC temperature, bind only the local cooling device to the active trip, and switch kernel/Bios control through `change_mode`. Cooling `set_cur_state` verifies current temperature and fan state before writing EC commands, reverting to BIOS auto mode on read failure. Suspend and module exit force fan auto mode.

## Dependencies
The file depends on ACPI EC access (`ec_read`, `ec_write`), DMI, platform devices, and the thermal framework. Hardware behavior is encoded in static BIOS tables rather than discovered dynamically.

## Integration Points
It integrates with `/sys/class/thermal` through a named thermal zone and cooling device, with module parameters for policy tuning, and with module autoloading through DMI aliases.

## Risks
The largest risk is unsafe EC command/register mismatch for unsupported BIOS revisions. `fanon` is clamped to 80 C and invalid fan state writes default to auto, but forced DMI parameters can bypass normal hardware matching. Thermal registration error paths can leave already registered pieces if a later step fails.

## Test/Build Signals
Build coverage comes from platform/x86 thermal, ACPI, DMI, and EC APIs. Runtime validation requires supported DMI hardware or forced product/BIOS parameters, plus checking thermal zone mode transitions, fan trip hysteresis, suspend/resume fan auto restoration, and invalid EC access fallback.
