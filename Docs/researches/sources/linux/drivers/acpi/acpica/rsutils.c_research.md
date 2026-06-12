# Research: sources/linux/drivers/acpi/acpica/rsutils.c

## Purpose
`rsutils.c` provides the utility layer around ACPICA resource conversion. It implements bitmask helpers, endian/alignment-safe field movers, optional resource-source string helpers, and method-evaluation wrappers for `_PRT`, `_CRS`, `_PRS`, `_AEI`, generic resource methods, and `_SRS`.

## Important APIs/Data Structures
- Low-level helpers: `acpi_rs_decode_bitmask`, `acpi_rs_encode_bitmask`, `acpi_rs_move_data`, `acpi_rs_set_resource_length`, `acpi_rs_set_resource_header`.
- Resource-source helpers: `acpi_rs_get_resource_source`, `acpi_rs_set_resource_source`; private helper `acpi_rs_strcpy`.
- Method wrappers: `acpi_rs_get_prt_method_data`, `acpi_rs_get_crs_method_data`, `acpi_rs_get_prs_method_data`, `acpi_rs_get_aei_method_data`, `acpi_rs_get_method_data`, `acpi_rs_set_srs_method_data`.
- Uses `struct acpi_buffer`, `union acpi_operand_object`, `struct acpi_namespace_node`, and `struct acpi_evaluate_info`.

## Control Flow
- Bitmask helpers translate between compact AML masks and expanded interrupt/channel lists.
- `acpi_rs_move_data` selects between memcpy for byte-sized moves and ACPICA move macros for 16/32/64-bit data to handle alignment and endianness correctly.
- Resource-source decode checks whether an optional string is present, computes rounded storage length, zeros that space, copies the string, and returns how much trailing storage was consumed. The reverse helper writes index and string back into AML and returns the resulting AML descriptor length.
- Method getter helpers evaluate the named ACPI method with an expected return type, call either `acpi_rs_create_resource_list` or `acpi_rs_create_pci_routing_table`, then release the returned operand object.
- `_SRS` setter allocates evaluation metadata, converts an internal resource list to AML, wraps it in a buffer operand, calls `acpi_ns_evaluate`, and cleans up references.

## Dependencies
- Calls into `rscreate.c` for list/table creation and AML creation.
- Used directly by `rsmisc.c` for primitive operations.
- Relies on ACPICA execution helpers such as `acpi_ut_evaluate_object`, `acpi_ut_create_internal_object`, `acpi_ns_evaluate`, and reference-count management.

## Integration Points
- `rsxface.c` public interfaces are thin wrappers around these method helpers.
- Conversion-table execution in `rsmisc.c` depends on these utilities for almost every nontrivial opcode.
- Namespace interaction via `_CRS`, `_PRS`, `_PRT`, `_AEI`, and `_SRS` makes this file the bridge between resource conversion and AML method execution.

## Risks
- `acpi_rs_set_resource_source` adds `string_length + 1` to AML length even though the decode side records `string_length` including the terminator; that asymmetry is worth scrutiny because it may intentionally over-reserve or may encode historical convention.
- Method helpers assume evaluated objects match expected ACPICA types and propagate failures directly.
- `_SRS` conversion allocates intermediate AML buffers, so memory-handling correctness is important.

## Test/Build Signals
- Built under `ACPI_RESOURCES` with normal trace macros but no compile guards.
- No direct tests exist; good runtime signals are successful method evaluation, correct resource-source round-trips, and correct `_SRS` invocation with reference cleanup.
