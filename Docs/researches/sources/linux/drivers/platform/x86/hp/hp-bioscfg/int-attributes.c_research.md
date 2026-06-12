# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/int-attributes.c

## Purpose

`int-attributes.c` implements integer-valued BIOS attributes. It exposes current value, bounds, scalar increment, display metadata, and type through sysfs, and validates writes against firmware-provided lower and upper bounds.

## Important APIs/Data Structures

- `struct integer_data` instances live in `bioscfg_drv.integer_data`.
- Sysfs files include `display_name_language_code`, `display_name`, `current_value`, `lower_bound`, `upper_bound`, `scalar_increment`, and `type`.
- `validate_integer_input()` parses decimal input and enforces read-only and range constraints.
- `expected_integer_types[]` validates package elements.
- `hp_populate_integer_package_data()` and `hp_populate_integer_buffer_data()` are the core populate entry points.

## Control Flow

The core allocates the integer array, enumerates WMI instances, and invokes package or buffer population. Package parsing converts string current values to integers, copies common metadata, handles optional prerequisites, and reads bounds/increment. Buffer parsing reads the current value as a string, then common data and integer bounds. A write to `current_value` follows the shared macro store path and calls `update_integer_value()` after firmware accepts it.

## Dependencies

The file depends on `bioscfg.h` helpers, `kstrtoint()`, sysfs/kobject APIs, and the HP integer attribute GUID supplied by the header.

## Integration Points

Integer attributes are created under `/attributes/<name>/` in the firmware-attributes class device. Writes use `hp_set_attribute()`, so password/SPM authentication set under `/authentication/` affects integer setting changes.

## Risks

Malformed current values can leave `current_value` at zero with only a warning. Range validation ignores `scalar_increment`, so firmware remains responsible for increment-specific enforcement. Shared attribute mode updates can affect all integer instances because the same `integer_current_val` attribute object is reused.

## Test/Build Signals

Validation should cover decimal parsing errors, lower/upper bound rejection, read-only rejection, package and buffer parsing, and unload removal. Runtime build smoke checks should confirm integer directories expose the expected sysfs files and that accepted writes update cached `current_value`.
