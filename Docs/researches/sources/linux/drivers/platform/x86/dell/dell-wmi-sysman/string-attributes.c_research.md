# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-sysman/string-attributes.c

## Purpose
This file implements Dell BIOS string attributes for the sysman firmware-attributes interface.

## Important APIs/data structures
`wmi_priv.str_data[]` caches attribute name, display metadata, default value, Dell modifier, and min/max string lengths. The sysfs group exposes these fields plus writable `current_value` and read-only `type`.

## Control flow
`alloc_str_data()` allocates the per-instance cache. `populate_str_data()` validates string and integer ACPI package elements, copies metadata, stores length bounds, and creates the sysfs group. `current_value_show()` re-queries firmware on each read. The generated store callback strips a trailing newline, calls `validate_str_input()` for length bounds, and then calls `set_attribute()`.

## Dependencies
It depends on the shared sysman header, WMI string-attribute GUID data, and BIOS attribute setting support.

## Integration points
`sysman.c` creates string attribute kobjects under the main attributes kset and delegates population/cleanup to this file.

## Risks
Only byte length from `strlen()` is validated, while firmware communication later converts to UTF-16. Non-ASCII user input may therefore have different byte and encoded-size behavior.

## Test/build signals
Runtime signals include string attributes with `min_length`, `max_length`, and `current_value`; valid writes within bounds should call the BIOS set interface, while too-short or too-long writes return `-EINVAL`.
