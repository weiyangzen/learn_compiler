# Research: sources/linux/drivers/acpi/acpica/acresrc.h

## Purpose
`acresrc.h` is the central interface for ACPICA resource conversion. It defines the opcodes, table formats, dispatch arrays, and public prototypes used to translate between raw AML resource descriptors and internal `struct acpi_resource` forms, and to dump those resources for debugger/disassembler use.

## Important APIs/Data Structures
- `struct acpi_rsconvert_info` describes one conversion-table step with `opcode`, internal resource offset, AML offset, and an auxiliary `value`.
- `ACPI_RSCONVERT_OPCODES` enumerates conversion primitives such as initialization, bitfield extraction, length/count handling, address copying, GPIO/serial special cases, and data moves.
- `struct acpi_rsdump_info` describes debugger/disassembler dump steps with an opcode, source offset, field name, and optional decode-string table.
- `ACPI_RSDUMP_OPCODES` enumerates display operations for flags, literals, integer widths, source fields, and titled sections.
- Public conversion entry points include `acpi_rs_create_resource_list`, `acpi_rs_create_aml_resources`, `acpi_rs_convert_aml_to_resources`, and `acpi_rs_convert_resources_to_aml`.
- Method helpers include `acpi_rs_get_crs_method_data`, `acpi_rs_get_prs_method_data`, `acpi_rs_get_prt_method_data`, `acpi_rs_get_aei_method_data`, and `acpi_rs_set_srs_method_data`.
- Length/header utilities include `acpi_rs_get_list_length`, `acpi_rs_get_aml_length`, `acpi_rs_set_resource_header`, and `acpi_rs_set_resource_length`.
- Global dispatch arrays such as `acpi_gbl_get_resource_dispatch[]`, `acpi_gbl_set_resource_dispatch[]`, and `acpi_gbl_convert_resource_serial_bus_dispatch[]` connect descriptor kinds to the correct conversion table.

## Control Flow
- Conversion is table-driven. A caller identifies a descriptor type, then looks up the matching conversion table in one of the dispatch arrays.
- The conversion engine walks a sequence of `acpi_rsconvert_info` entries and interprets each opcode to copy, count, validate, or synthesize descriptor fields.
- AML-to-resource and resource-to-AML flows share the same conceptual opcode vocabulary, which keeps descriptor semantics centralized instead of hardcoding per-descriptor logic in many places.
- Debug/resource dump flows mirror the same pattern: a descriptor kind selects a `struct acpi_rsdump_info` table, and the dump engine renders fields according to the per-entry opcode.

## Dependencies
- Directly includes `amlresrc.h` because AML descriptor overlays are required for offsets and layout.
- Assumes the existence of ACPICA core types like `struct acpi_resource`, `union acpi_operand_object`, `struct acpi_buffer`, `struct acpi_namespace_node`, and `acpi_status`.
- Uses `ACPI_OFFSET` and ACPICA integer typedefs to compute byte offsets into internal and AML structures.

## Integration Points
- Namespace/resource evaluation paths use the `acpi_rs_get_*_method_data` helpers to fetch `_CRS`, `_PRS`, `_PRT`, `_AEI`, and `_SRS` data.
- Debugger and disassembler code consume the dump tables and `acpi_rs_dump_resource_list` / `acpi_rs_dump_irq_list` when presenting decoded resources.
- Serial-bus and GPIO resource support is integrated through specialized dispatch arrays and dedicated conversion tables declared here.

## Risks
- The interface is offset-driven and byte-packed, so structure layout mistakes or mismatched packing assumptions can corrupt parsing.
- Serial-bus, GPIO, and vendor-defined resource handling add many special cases; omissions in the dispatch arrays can leave descriptor classes unsupported or partially decoded.
- The same tables are used in both directions. A malformed table can break import and export symmetry at once.
- The `#pragma pack(1)` logic is gated on alignment/pointer capability macros; builds on stricter architectures are sensitive to these assumptions.

## Test/Build Signals
- `#pragma pack(1)` and the surrounding architecture/compiler guards are a strong build signal that binary layout compatibility matters.
- `#ifdef ACPI_DEBUGGER` and `#if defined(ACPI_DEBUG_OUTPUT) || defined(ACPI_DEBUGGER)` show that some interfaces exist only in debug/disassembler builds.
- The presence of mirrored get/set tables plus dump tables suggests round-trip conversion and debug output are the primary behavioral checks, even though the header itself contains no tests.
