# Research: sources/linux/drivers/power/supply/power_supply_sysfs.c

## Purpose
This file implements the sysfs and uevent interface for the power_supply class. It maps `enum power_supply_property` values to lowercase attribute names, formats integer/string/enum properties, parses writes, controls attribute visibility, emits uevent variables, and exposes helper parsers/formatters for charge behaviours and charge types.

## Important APIs/Data Structures
`struct power_supply_attr` binds a property name, sysfs attribute name, `device_attribute`, and optional enum text table. `power_supply_attrs[]` is indexed by `POWER_SUPPLY_PROP_*` and defines the sysfs surface for all known properties. `power_supply_attr_groups[]` contains the main property group and an `extensions` link group.

Key functions include `power_supply_init_attrs`, `power_supply_show_property`, `power_supply_store_property`, `power_supply_attr_is_visible`, `power_supply_uevent`, `power_supply_charge_behaviour_show/parse`, `power_supply_charge_types_show/parse`, and extension sysfs link add/remove helpers.

## Control Flow
At class initialization, `power_supply_init_attrs()` lowercases property names, fills each `device_attribute`, and builds the attribute array. Visibility checks hide unknown properties, always expose `type`, and otherwise expose properties only if `power_supply_has_property()` says the base descriptor, battery info, or an extension owns them. Writable properties get owner-write permission.

Reads call `power_supply_format_property()`. The formatter obtains the value from `power_supply_get_property()` except for `TYPE`, formats USB type and available enum sets specially, formats charge behaviour and charge types with available values unless building a uevent, prints strings for model/manufacturer/serial, and otherwise prints enum text or integers. Writes parse enum text with space/underscore tolerance or parse an integer, then call `power_supply_set_property()`.

Uevent generation adds `POWER_SUPPLY_NAME`, skips freed properties during remove, adds `TYPE`, then iterates all attributes and adds `POWER_SUPPLY_<PROP>=<value>` variables, ignoring common absent/no-data cases.

## Dependencies
The file depends on sysfs/device core APIs, string helpers, ctype, slab allocation, public power_supply enums and property callbacks, and the private power_supply extension helpers.

## Integration Points
`power_supply_core.c` installs `power_supply_attr_groups` on every power_supply device and calls `power_supply_uevent()` through the class. Extension registration uses this file to create or remove links under the `extensions` group. Drivers indirectly expose their property callbacks through these sysfs attributes.

## Risks
`power_supply_attrs[]` must stay aligned with `enum power_supply_property`; missing entries are warned and get `_err_<n>` names. Enum formatting rejects active values not marked available, so descriptors must set `usb_types`, `charge_types`, and `charge_behaviours` correctly. Uevent generation iterates all known properties and can call into driver callbacks often, so callbacks must tolerate early, absent, or stale data. Store paths allow numeric enum writes in addition to text, which drivers should validate if only a subset is allowed.

## Test/Build Signals
Build with `CONFIG_SYSFS`. Runtime signals include expected lowercase sysfs files for each supported property, `type` always visible, write permissions only on writable properties, USB/charge enum attributes showing bracketed active values among available options, successful charge type/behaviour parsing with spaces or underscores, complete `POWER_SUPPLY_*` uevents on change, and extension links appearing under `extensions/`.
