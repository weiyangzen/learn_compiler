# Research: sources/linux/drivers/power/supply/surface_battery.c

## Purpose
`surface_battery.c` is a Microsoft Surface System Aggregator Module battery driver for 7th-generation Surface devices. It translates SSAM battery requests/events into Linux power_supply batteries, handling ACPI-like `_STA`, `_BIX`, `_BST`, and `_BTP` data.

## Important APIs and Data Structures
- SSAM request macros define synchronous requests for status (`ssam_bat_get_sta`), static info (`ssam_bat_get_bix`), dynamic state (`ssam_bat_get_bst`), and trip point (`ssam_bat_set_btp`).
- `struct spwr_bix` and `struct spwr_bst` mirror ACPI battery info/state payloads and are size-checked.
- `struct spwr_battery_device` stores SSAM device, power-supply descriptor, delayed work, notifier, lock, cached STA/BIX/BST data, timestamp, and alarm threshold.
- Two property arrays switch between energy-based and charge-based units depending on BIX `power_unit`.
- `alarm` sysfs attribute maps to the SSAM battery trip point.

## Control Flow
- `surface_battery_probe()` gets match data, allocates state, initializes notifier/descriptor/work, stores drvdata, and registers the battery.
- Registration validates SSAM status, loads BIX/BST, initializes the alarm to design warning capacity when present, selects property set by power unit, registers the power supply, and registers the SSAM notifier.
- Property reads lock state, refresh BST using a `cache_time` window, reject most properties when no battery is present, then convert little-endian fields into power_supply values.
- SSAM events recheck full/static info or dynamic status and call `power_supply_changed()`.
- External power changes schedule a delayed BST refresh to handle firmware not sending state-change events when full.

## Dependencies
- Surface Aggregator device framework, SSAM notifier/event registry, power_supply, mutexes, delayed work, sysfs attributes, jiffies cache timing, and unaligned little-endian accessors.
- Match table covers `BAT/SAM` `BAT1` and `BAT/KIP` `BAT2`.

## Integration Points
- Registers Surface batteries as `BAT1` or `BAT2`.
- Uses SSAM event registries `SAM` and `KIP` depending on matched device.
- Exposes standard battery properties plus a writable `alarm` sysfs attribute through the power_supply device.
- Resume path rechecks full/static state.

## Risks
- `cache_time` can hide rapid state changes until the cache expires, except when explicit events force refresh.
- The driver assumes BIX power unit never changes; it warns on change but does not rebuild property descriptors.
- Unsupported SSAM event CIDs for protection and DPTF are acknowledged but not implemented.
- Property values depend on firmware-provided ACPI-like fields; unknown sentinel values return `-ENODATA` and can leave user space with partial battery data.

## Test/Build Signals
- Build signal is `module_ssam_device_driver(surface_battery_driver)`.
- Runtime validation should cover both BAT1 and BAT2 matches, energy and charge unit modes, absent/present transitions, alarm set/show, SSAM event filtering by instance ID, delayed external-power refresh, and resume recheck behavior.
