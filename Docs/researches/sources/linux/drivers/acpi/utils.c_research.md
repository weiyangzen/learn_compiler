# Research: sources/linux/drivers/acpi/utils.c

## Purpose
Provides shared ACPI utility helpers for object evaluation, package extraction, handle-list manipulation, logging, hotplug helper method calls, `_DSM` access, device matching, platform matching, and a few boot-parameter conveniences used across the ACPI driver subtree.

## Important APIs/data structures
- Evaluation/parsing helpers:
  - `acpi_extract_package()`
  - `acpi_evaluate_integer()`
  - `acpi_evaluate_reference()`
  - `acpi_get_local_u64_address()` / `acpi_get_local_address()`
  - `acpi_get_subsystem_id()`
  - `acpi_get_physical_device_location()`
- Handle-list utilities:
  - `acpi_handle_list_equal()`
  - `acpi_handle_list_replace()`
  - `acpi_handle_list_free()`
  - `acpi_device_dep()`
- Hotplug/method helpers:
  - `acpi_evaluate_ost()`
  - `acpi_execute_simple_method()`
  - `acpi_evaluate_ej0()`
  - `acpi_evaluate_lck()`
  - `acpi_evaluate_reg()`
- Logging helpers:
  - `acpi_handle_path()`
  - `acpi_handle_printk()`
  - `__acpi_handle_debug()`
  - `acpi_evaluation_failure_warn()`
- Device/firmware feature queries:
  - `acpi_has_method()`
  - `acpi_evaluate_dsm()`
  - `acpi_check_dsm()`
  - `acpi_dev_uid_to_integer()`
  - `acpi_dev_found()`
  - `acpi_dev_present()`
  - `acpi_dev_get_next_match_dev()`
  - `acpi_dev_get_first_match_dev()`
  - `acpi_reduced_hardware()`
  - `acpi_match_platform_list()`
- Misc shared state:
  - `acpi_video_backlight_string` with boot parameter parsing `acpi_backlight=`

## Control flow
- Package/reference extraction:
  - `acpi_extract_package()` validates an ACPICA package against a format string and packs the result into a caller-provided or auto-allocated buffer.
  - `acpi_evaluate_reference()` evaluates a package and converts local references into a linear `acpi_handle_list`.
- Simple integer/address helpers wrap ACPICA object evaluation and normalize Linux errno/status handling.
- Handle-list helpers support replacement/free/equality checks used by enumeration and thermal code.
- Hotplug helpers build standard ACPI argument lists for `_OST`, `_EJ0`, `_LCK`, and `_REG`.
- `_DSM` helpers build the standard four-argument invocation, tolerate non-package fourth arguments, and decode function-support bitmasks from either integer or buffer returns.
- Device-presence helpers search the ACPI bus for matching HIDs/UIDs/HRVs after enumeration has run.
- Platform-matching helper compares OEM ID/table ID/revision predicates against an ACPI table header.

## Dependencies
- ACPICA object evaluation, namespace lookup, table-header access, PLD decoding, and full-path queries.
- ACPI bus/global state from sibling code, notably `acpi_bus_type`, `acpi_device_lock`, and bus ID lists populated by `scan.c`.
- Linux helpers for allocation, string conversion, interrupt-context detection, dynamic debug, and GUID formatting.

## Integration points
- Heavily used by `scan.c`, `sleep.c`, `thermal.c`, and other ACPI drivers for common method invocations and list handling.
- Logging helpers provide the standard “ACPI: <path>” message style used throughout this subtree.
- Device-presence iterators rely on scan-time enumeration having already completed.
- The backlight boot parameter is exposed here because `__setup` parsing cannot live in a module-only video helper.

## Risks
- `acpi_extract_package()` is format-string-driven and sensitive to exact ACPICA object types; firmware deviations return parse errors.
- Some helpers translate ACPICA failures to Linux errno while others expose raw `acpi_status`, so callers need to understand each contract.
- `acpi_handle_path()` cannot safely run in interrupt context and returns `NULL` there, which logging paths must tolerate.
- `acpi_check_dsm()` only interprets up to 64 function bits from the returned buffer.

## Test/build signals
- Build signals:
  - many exported symbols, including GPL-only ones, indicate this file is a foundational library for the ACPI driver directory.
  - dynamic-debug support is conditional on `CONFIG_DYNAMIC_DEBUG`.
- Runtime signals:
  - numerous debug/warn paths surface evaluation failures, invalid `_SUB` contents, missing `_EJ0`, `_DSM` errors, and device/path lookup issues.
