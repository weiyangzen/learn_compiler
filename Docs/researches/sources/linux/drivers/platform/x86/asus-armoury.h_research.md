# Research: sources/linux/drivers/platform/x86/asus-armoury.h

## Purpose

`asus-armoury.h` defines shared helpers, sysfs attribute-generation macros, and DMI power limit data used by `asus-armoury.c`. Its role is to reduce repetitive firmware-attributes boilerplate and centralize board-specific ROG power tuning limits.

## Important APIs/Data Structures

- `armoury_attr_uint_store()` and `armoury_attr_uint_show()` are declared for macro-generated store/show handlers.
- `__ASUS_ATTR_RO`, `__ASUS_ATTR_RW`, `ASUS_WMI_SHOW_INT`, and `__WMI_STORE_INT` generate low-level `kobj_attribute` handlers.
- `ASUS_ATTR_GROUP_BOOL_RO`, `ASUS_ATTR_GROUP_BOOL_RW`, `ASUS_ATTR_GROUP_ENUM_INT_RO`, `ASUS_ATTR_GROUP_BOOL`, `ASUS_ATTR_GROUP_ENUM`, and `ASUS_ATTR_GROUP_INT_VALUE_ONLY_RO` generate firmware attribute groups.
- `ASUS_ATTR_GROUP_ROG_TUNABLE()` generates current/default/min/max/increment/display/type attributes for ROG tunables.
- `struct power_limits` contains min/default/max limits for CPU/APU/platform/NVIDIA power attributes.
- `struct power_data` groups AC and DC limits and a `requires_fan_curve` flag.
- `power_limits[]` is a DMI table keyed mainly by board name, with embedded `struct power_data` and `struct power_limits` entries.

## Control Flow

This header does not execute directly, but its macros expand into static sysfs show/store functions, attribute arrays, and `struct attribute_group` definitions in `asus-armoury.c`. Generic boolean and enum groups call into `armoury_attr_uint_store()` and `armoury_attr_uint_show()`. ROG tunable groups call `get_current_tunables()`, validate that limits exist, expose defaults derived from `_def` or `_max`, and use the generic integer store helper to send bounded WMI writes while updating the cached tunable value.

## Dependencies

The header depends on DMI, platform device, sysfs, and fixed-width types from kernel headers. Macro expansions assume the including C file provides `enum_type_show()`, `int_type_show()`, `get_current_tunables()`, and `struct rog_tunables` with members matching `struct power_limits` field prefixes.

## Integration Points

The primary integration point is `asus-armoury.c`, which includes this header to generate firmware attribute groups and to initialize power tuning from `power_limits[]`. DMI integration happens through `dmi_first_match(power_limits)`. Sysfs integration happens through generated `struct attribute_group` objects consumed by `sysfs_create_group()`.

## Risks

The macros are tightly coupled to naming conventions: `_attrname`, `_fsname`, `struct rog_tunables` members, and `struct power_limits` fields must match exactly. Because the header defines a static DMI table, including it in multiple translation units would duplicate data and generated symbols; it is intended for one consumer. The power limit table embeds compound literals as `driver_data`, so object lifetime is static only because the table itself is static. Missing or zero max fields suppress power tunables in `asus-armoury.c`, which is safer but can hide support if the table is incomplete.

## Test/Build Signals

Build signals include successful macro expansion in `asus-armoury.c` without duplicate symbol or missing helper errors. Runtime signals are indirect: board DMI matches should initialize AC/DC tunables, generated groups should expose the expected firmware-attributes files, and tunable writes should enforce the min/max values defined in `struct power_limits`.
