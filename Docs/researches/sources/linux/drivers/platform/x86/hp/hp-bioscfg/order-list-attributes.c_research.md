# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/order-list-attributes.c

## Purpose

`order-list-attributes.c` implements ordered-list BIOS attributes. It exposes the current list order, available elements, display metadata, and type, while translating between firmware comma-separated values and sysfs semicolon-separated presentation.

## Important APIs/Data Structures

- `struct ordered_list_data` instances live in `bioscfg_drv.ordered_list_data`.
- `replace_char_str()` rewrites delimiters in cached or input strings.
- `validate_ordered_list_input()` converts semicolons to commas before firmware writes; BIOS performs actual semantic validation.
- Sysfs files include `display_name_language_code`, `display_name`, `current_value`, `elements`, and `type`.
- `expected_order_types[]` validates package data layout.

## Control Flow

Population mirrors other attribute types. The package path decodes common metadata, converts firmware current values from commas to semicolons, reads/clamps element counts, and splits the element list. The buffer path reads current value, common metadata, element count, and element strings. Stores convert user semicolons back to commas, send the firmware write through `hp_set_attribute()`, then cache the converted string.

## Dependencies

The file depends on `bioscfg.h`, common WMI parsing helpers, kobject/sysfs APIs, and firmware delimiter conventions.

## Integration Points

Ordered-list directories are created under the main hp-bioscfg `attributes` kset. They integrate with the shared credential and setting path through the `ATTRIBUTE_PROPERTY_STORE` macro.

## Risks

Validation is intentionally shallow and relies on BIOS to reject invalid orderings. Delimiter conversion mutates the write buffer before firmware submission and cache update, which means sysfs input format and firmware format differ. Package parsing of the list elements is fragile because it decodes and splits firmware strings while also clamping counts.

## Test/Build Signals

Tests should verify comma-to-semicolon presentation, semicolon-to-comma writes, oversized element count clamping, duplicate or malformed package handling, and sysfs group cleanup. Runtime validation should include accepted and rejected reordered lists on real firmware.
