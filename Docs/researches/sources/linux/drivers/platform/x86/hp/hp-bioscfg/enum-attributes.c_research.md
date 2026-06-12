# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/enum-attributes.c

## Purpose

`enum-attributes.c` implements BIOS enumeration attributes for hp-bioscfg. It parses firmware-provided possible values, exposes the current value and metadata in sysfs, validates writes against the possible-value list, and cleans up enumeration sysfs groups.

## Important APIs/Data Structures

- `GET_INSTANCE_ID(enumeration)` resolves a sysfs kobject to an index in `bioscfg_drv.enumeration_data`.
- Sysfs files include `display_name_language_code`, `display_name`, `current_value`, `possible_values`, and `type`.
- `hp_alloc_enumeration_data()` allocates one `struct enumeration_data` per WMI instance.
- `expected_enum_types[]` validates ACPI package element types.
- `hp_populate_enumeration_package_data()` and `hp_populate_enumeration_buffer_data()` populate cached data and create the sysfs group.

## Control Flow

Core enumeration calls the allocation helper, then calls the package or buffer populate path for each WMI instance. The package path decodes hex strings, handles optional prerequisite and possible-value arrays, clamps oversized counts, fills common fields, and creates sysfs files. The buffer path reads UTF-16 strings and integers in BIOS-defined order. Stores to `current_value` use the shared macro: validate against `possible_values`, call firmware write, update cached value, possibly mark pending reboot, and clear credentials.

## Dependencies

The file depends on `bioscfg.h` for global state, parsing helpers, sysfs macros, limits, WMI GUIDs, and write transport.

## Integration Points

Enumeration attributes appear under the main `attributes` kset and are populated by `bioscfg.c` through the enumeration GUID. Writes integrate with `hp_set_attribute()` in `biosattr-interface.c`.

## Risks

Firmware possible-value counts can exceed fixed storage and are clamped. Package parsing must track `eloc` carefully when optional arrays are absent. Writes fail if the exact string does not match cached possible values, so escaping and conversion consistency is critical. Mode updates use a shared `enumeration_current_val` object.

## Test/Build Signals

Tests should verify allocation with zero and nonzero instance counts, parsing of package and buffer formats, semicolon-separated `possible_values`, rejection of invalid writes, read-only permission behavior, and sysfs group removal on unload.
