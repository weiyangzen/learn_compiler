# Research: sources/linux/drivers/power/supply/power_supply.h

## Purpose
This private header declares internal interfaces shared by the power_supply core, sysfs, LED trigger, and hwmon support files. It is not the public consumer API; it connects optional class subsystems behind configuration guards.

## Important APIs/Data Structures
The header forward-declares `struct device`, `struct device_type`, and `struct power_supply`, and declares internal helpers such as `power_supply_property_is_writeable`, `power_supply_has_property`, and `power_supply_ext_has_property`.

`struct power_supply_ext_registration` tracks registered property extensions with a list node, extension descriptor, owning device, and extension-private data. `power_supply_for_each_extension(pos, psy)` wraps list iteration and asserts that `psy->extensions_sem` is held.

Conditional declarations cover sysfs (`power_supply_init_attrs`, `power_supply_uevent`, `power_supply_attr_groups`, extension link helpers), LED triggers (`power_supply_update_leds`, create/remove triggers), and hwmon (`power_supply_add_hwmon_sysfs`, remove hwmon sysfs). Disabled configurations provide inline no-op stubs.

## Control Flow
There is no standalone runtime control flow. The header controls compilation by routing callers either to real subsystem functions or to no-op stubs depending on `CONFIG_SYSFS`, `CONFIG_LEDS_TRIGGERS`, and `CONFIG_POWER_SUPPLY_HWMON`.

## Dependencies
It depends on lockdep for the extension-iteration assertion and on public power_supply type definitions being visible to including C files. Subsystem-specific dependencies are hidden behind configuration guards.

## Integration Points
`power_supply_core.c` uses these declarations to initialize sysfs attributes, create/remove LED triggers, add/remove hwmon devices, and manage extension sysfs links. `power_supply_sysfs.c`, `power_supply_leds.c`, and `power_supply_hwmon.c` provide the real implementations when enabled.

## Risks
The extension iterator requires the caller to hold `extensions_sem`; bypassing that lock would violate the lockdep assertion and risk list corruption. Because disabled subsystem functions are no-ops, feature-dependent behavior can silently disappear in configurations without sysfs, LED triggers, or hwmon. The header is private, so external drivers should not depend on these symbols directly.

## Test/Build Signals
Build signals are successful compilation of the power_supply core with combinations of `CONFIG_SYSFS`, `CONFIG_LEDS_TRIGGERS`, and `CONFIG_POWER_SUPPLY_HWMON` enabled and disabled. Runtime signals are indirect: sysfs attributes, LED triggers, hwmon devices, and extension links appear only when their configs are enabled.
