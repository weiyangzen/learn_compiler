# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/string-attributes.c

## Purpose

`string-attributes.c` implements string-valued BIOS attributes. It exposes current value, length bounds, display metadata, and type through sysfs, and validates writes against firmware-provided minimum and maximum lengths.

## Important APIs/Data Structures

- `struct string_data` instances live in `bioscfg_drv.string_data`.
- Sysfs files include `display_name_language_code`, `display_name`, `current_value`, `min_length`, `max_length`, and `type`.
- `validate_string_input()` enforces read-only state and length bounds.
- `expected_string_types[]` validates ACPI package layout.
- `hp_populate_string_package_data()` and `hp_populate_string_buffer_data()` populate each instance and create the sysfs group.

## Control Flow

The core allocates string data, then for each WMI object chooses package or buffer parsing. Package parsing decodes hex strings, handles optional prerequisite arrays, reads common fields and length bounds, and fills `current_value`. Buffer parsing reads current value, common data, and length bounds in firmware order. Writes to `current_value` use the shared macro path to validate, send the setting, cache the accepted value, signal pending reboot when required, and clear credentials.

## Dependencies

The file depends on `bioscfg.h`, common parsing helpers, sysfs/kobject APIs, string helpers, and the HP string attribute WMI GUID.

## Integration Points

String attributes appear under the hp-bioscfg `attributes` kset and use the shared BIOS setting transport. Display names may be rewritten by `hp_friendly_user_name_update()` for Scheduled Power-On entries.

## Risks

Length validation uses byte length of the sysfs input string after newline stripping, while firmware uses UTF-16 buffers. Package conversion failures can be skipped, leaving fields defaulted. Shared current-value attribute mode mutation can affect all instances.

## Test/Build Signals

Tests should cover min/max length acceptance and rejection, read-only behavior, package and buffer parsing, friendly display-name updates, credential clearing after writes, and cleanup on module unload.
