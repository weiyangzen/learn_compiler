# Research: sources/linux/include/linux/fw_table.h

## Purpose
This header defines shared firmware table parsing helpers for ACPI and ACPI-like tables, including CXL CDAT users. It provides generic subtable handler plumbing and export macros that adapt to ACPI-library or CXL-library builds.

## Important APIs/Data Structures
`acpi_tbl_entry_handler` and `acpi_tbl_entry_handler_arg` are callback types for parsed subtables. `struct acpi_subtable_proc` describes expected IDs, handlers, optional arguments, and match counts. `union fw_table_header` abstracts ACPI and CDAT table headers. `union acpi_subtable_headers` covers common, HMAT, PRMT, CEDT, and CDAT subtable headers. APIs include `acpi_parse_entries_array()` and `cdat_table_parse()`.

## Control Flow
Callers provide a table header, length constraints, and an array of subtable processors. The parser walks table entries up to maximum length or entry count, dispatches matching handlers, and updates counts. CDAT parsing filters by CDAT entry type and invokes argument-aware handlers.

## Dependencies
This header assumes ACPI table structures are visible from ACPI headers and uses config checks for `CONFIG_ACPI` and `CONFIG_CXL_BUS`.

## Integration Points
ACPI subsystems use it for table parsing. CXL is called out as the non-ACPI firmware-table library consumer, with `EXPORT_SYMBOL_FWTBL_LIB()` selecting ACPI or CXL symbol namespaces.

## Risks
Parser callers must provide correct table sizes and maximum lengths to avoid malformed firmware data traversal. Export namespace selection changes symbol visibility depending on ACPI/CXL configuration.

## Test/Build Signals
Build with ACPI only, CXL without ACPI-library export assumptions, and combined configurations. Runtime signals include ACPI table parsing tests and CXL CDAT parsing against malformed and valid firmware tables.
