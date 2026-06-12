# Research: sources/linux/drivers/acpi/battery.c

## Purpose
Implements the generic ACPI battery driver that turns firmware battery objects into Linux `power_supply` devices, exposes battery state and metadata to userspace, manages ACPI battery alarms, and applies a set of firmware-specific quirks for broken `_BIF`, `_BIX`, `_BST`, and notification behavior.

## Important APIs/Data Structures
- `struct acpi_battery`: central per-device state, including cached `_BST`/`_BIF`/`_BIX` fields, alarm state, quirk flags, notifier state, and the registered `power_supply`.
- `acpi_battery_get_property()`: power-supply callback translating cached ACPI fields into `POWER_SUPPLY_PROP_*` values.
- `extract_package()`, `extract_battery_info()`: decode ACPI package objects into `struct acpi_battery` fields using offset tables.
- `acpi_battery_get_info()`, `acpi_battery_get_state()`, `acpi_battery_get_status()`: firmware accessors for `_BIF`/`_BIX`, `_BST`, and `_STA`.
- `sysfs_add_battery()`, `sysfs_remove_battery()`: register/unregister the `power_supply` object and select the property set based on reporting units and broken-capacity handling.
- Battery hook API: `battery_hook_register()`, `battery_hook_unregister()`, `devm_battery_hook_register()` let other drivers attach platform-specific battery attributes through add/remove callbacks.
- `acpi_battery_update()`, `acpi_battery_refresh()`, `acpi_battery_notify()`: refresh path used for initial probe, hot events, and resume.

## Control Flow
Probe starts in `acpi_battery_probe()`: it resolves the ACPI companion, defers if `_DEP` dependencies are unmet, allocates `struct acpi_battery`, records whether `_BIX` exists, and calls `acpi_battery_update_retry()` to survive EC instability during boot. A successful probe registers a PM notifier, enables wakeup, and installs an ACPI notify handler.

Regular state collection flows through `acpi_battery_update()`. It first reevaluates `_STA`; if the battery is absent it tears down sysfs state and clears the cache timestamp. For the first successful present state it fetches `_BIX` or `_BIF`, initializes `_BTP` alarm support, then fetches `_BST`, applies quirk fixups, and registers the `power_supply` if needed. Critical/alarm-low states trigger `acpi_pm_wakeup_event()`.

Userspace reads come through `acpi_battery_get_property()`. That callback lazily refreshes `_BST` with cache throttling (`cache_time`) and computes status, capacity, and units while compensating for firmware bugs such as percentage-based capacity reporting and ThinkPad mAh/mWh confusion.

Notifications enter `acpi_battery_notify()`. It serializes updates with `update_lock`, optionally delays processing for known-firmware lag, refreshes info on `ACPI_BATTERY_NOTIFY_INFO`, reruns the update path, emits ACPI netlink/notifier-chain events, and calls `power_supply_changed()` if the battery object survived the refresh. Suspend/resume is split between a PM notifier for post-suspend/hibernate refreshes and `acpi_battery_resume()` which invalidates the cache and rechecks presence.

## Dependencies
- ACPI core helpers: `acpi_evaluate_object()`, `acpi_execute_simple_method()`, `acpi_has_method()`, notify-handler registration, status helpers, wakeup helpers, and ACPI netlink/notifier integration.
- Power-supply subsystem: `power_supply_register()`, `power_supply_changed()`, property enums, and `power_supply_is_system_supplied()`.
- DMI and quirk infrastructure for model-specific workarounds.
- PM notifier infrastructure and platform-driver registration.
- External hook contract from `<acpi/battery.h>` for platform extensions.

## Integration Points
- Registers as the `acpi-battery` platform driver for `PNP0C0A` and `MSHW0146`.
- Exposes standard battery properties via the power-supply core rather than custom sysfs.
- Participates in global ACPI event delivery through `acpi_dev_install_notify_handler()`, ACPI netlink events, and `acpi_notifier_call_chain()`.
- Provides a reusable battery-hook API that other ACPI/platform drivers can use to add or remove battery-specific extensions around hotplug.
- Uses `device_init_wakeup()` and `acpi_pm_wakeup_event()` so low-battery and battery-related changes can wake the system.

## Risks
- The driver trusts firmware package layouts enough to decode by fixed index tables; malformed `_BIF`/`_BIX`/`_BST` packages fail the update path and can suppress device registration.
- Several paths compensate for widely varying firmware bugs, so regressions are easy if quirk ordering changes, especially around percentage capacity, unit conversion, and degraded full-charge handling.
- Notification timing is firmware-sensitive; the explicit sleep workaround in `acpi_battery_notify()` indicates race-prone state transitions where immediate `_BST` reads can be stale.
- Hook registration/removal touches all live batteries under a global mutex; misbehaving hook callbacks can destabilize battery hotplug and force hook unloading.
- `acpi_battery_refresh()` re-registers the power-supply device if units change, which can surprise consumers expecting stable sysfs identity.

## Test/Build Signals
- Built when the ACPI battery driver is enabled and registered via `module_init(acpi_battery_init)`.
- Probe success is logged with slot and presence information; quirked `_BIX` fallback and invalid rate handling emit warnings.
- Useful runtime signals include `power_supply` presence, alarm sysfs availability, ACPI notification behavior, and wakeup behavior after suspend/resume.
- Failure modes are visible through `_STA`, `_BIF`/`_BIX`, `_BST`, or `_BTP` evaluation errors and through missing `power_supply` registration.
