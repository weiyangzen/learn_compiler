# Research: sources/linux/drivers/acpi/acpica/utdecode.c

## Purpose
`utdecode.c` converts ACPICA enum-like values, descriptor types, names, notify values, and parser argument types into readable strings. It is a diagnostics/metadata helper rather than a stateful algorithm file.

## Important APIs/data structures
- Region/event/type helpers: `acpi_ut_get_region_name()`, `acpi_ut_get_event_name()`, `acpi_ut_get_type_name()`, `acpi_ut_valid_object_type()`.
- Descriptor/object helpers: `acpi_ut_get_object_type_name()`, `acpi_ut_get_node_name()`, `acpi_ut_get_descriptor_name()`, `acpi_ut_get_reference_name()`, `acpi_ut_get_mutex_name()`.
- Debugger-oriented decoders under `ACPI_DEBUG_OUTPUT || ACPI_DEBUGGER`: `acpi_ut_get_notify_name()` and `acpi_ut_get_argument_type_name()`.
- Static tables include `acpi_gbl_ns_properties`, region/event/type-name arrays, descriptor-name arrays, notify-name arrays, and parser-argument arrays.

## Control flow
Most functions are bounds-checked table lookups. `acpi_ut_get_region_name()` also handles user-defined, data-table, and fixed-hardware space IDs specially. `acpi_ut_get_object_type_name()` validates the descriptor before converting its `common.type`, emitting debug output for invalid descriptors. `acpi_ut_get_node_name()` handles root-node and invalid-descriptor cases, then repairs the nameseg in place before returning it.

Notify decoding branches by numeric ranges defined by the ACPI specification: generic, reserved, object-specific, device-specific, and hardware-specific values. Argument-type decoding similarly bounds-checks the parser token class and indexes a string table.

## Dependencies
- Includes `accommon.h`, `acnamesp.h`, and `amlcode.h`.
- Uses namespace helper `acpi_ut_repair_name()` and descriptor macros.
- Several decoders are compiled only when debug features are enabled.

## Integration points
This file is used pervasively by logging, tracing, exception handling, and object-lifecycle code. It provides the human-readable vocabulary that other modules print when diagnosing firmware or ACPICA internal state.

## Risks
- Several helpers return generic fallback strings rather than failing, which is good for diagnostics but can hide invalid values unless callers also inspect the underlying numeric IDs.
- `acpi_ut_get_node_name()` repairs namespace names in place before returning them, so a diagnostic call can mutate corrupted metadata into a normalized printable form.
- Table contents must stay synchronized with the corresponding ACPICA enums; drift would silently mislabel diagnostics.

## Test/build signals
There are no unit tests. Build-time gates around debugger/debug-output helpers are the main structural signal. Runtime confirmation comes from readable strings appearing in logs instead of raw numeric codes.
