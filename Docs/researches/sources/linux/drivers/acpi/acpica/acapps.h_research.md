# Research: sources/linux/drivers/acpi/acpica/acapps.h

## Purpose
`acapps.h` is a shared application-side header for ACPICA tools rather than kernel runtime code. It centralizes sign-on text, usage macros, getopt state, file/table helper prototypes, and disassembler-oriented utility entry points used by ACPICA userland tools such as iASL and related utilities.

## Important APIs/Data Structures
- Branding and banner macros: `ACPICA_NAME`, `ACPICA_COPYRIGHT`, `ACPI_COMMON_SIGNON`, `ACPI_COMMON_HEADER`, `ACPI_COMMON_BUILD_TIME`.
- CLI helper macros: `ACPI_USAGE_HEADER`, `ACPI_USAGE_TEXT`, `ACPI_OPTION`.
- Status guards: `ACPI_CHECK_STATUS` and `ACPI_CHECK_OK`.
- File/table helpers: `ac_get_all_tables_from_file()`, `ac_delete_table_list()`, `ac_validate_table_header()`, `cm_get_file_size()`.
- Namespace/disassembler helpers: `acpi_dm_cross_reference_namespace()`, `acpi_dm_dump_tree()`, `acpi_dm_convert_parse_objects()`, `ad_write_table()`, and filename utilities.

## Control Flow
This header does not implement runtime logic itself; it defines the interface layer that ACPICA applications use in a typical flow of parsing CLI options, loading one or more ACPI tables from files, building or cross-referencing parse trees, then writing derived outputs such as disassembly or extracted tables.

## Dependencies
It depends on ACPICA application types like `struct acpi_new_table_desc`, parser/disassembler structures, `FILE`, and optional standard headers via `ACPI_USE_STANDARD_HEADERS`. It assumes the application build, not the kernel build.

## Integration Points
The integration points are ACPICA utilities, especially tools that read tables from files, generate filenames, emit table artifacts, or walk parse trees for disassembly and namespace analysis.

## Risks
The risk surface is mostly interface drift: if application code, getopt globals, or file/table structures change, many small utilities can break together. Because it mixes banners, CLI support, file helpers, and disassembler hooks, it is also easy for application-only declarations to leak assumptions across unrelated tools.

## Test/Build Signals
Build signals come from application-side compilation under ACPICA utility configurations. The version and build-time macros, plus the declared file-processing entry points, suggest integration testing around table loading, disassembly, and generated output naming rather than unit testing inside this header.
