# Research: sources/linux/tools/power/acpi/tools/acpidump/apdump.c

## Purpose

`apdump.c` contains acpidump's ACPI table validation, length calculation, and dump routines for all tables, named tables, physical addresses, and binary input files.

## Important APIs and Data Structures

Public functions include `ap_is_valid_header()`, `ap_is_valid_checksum()`, `ap_get_table_length()`, `ap_dump_all_tables()`, `ap_dump_table_by_address()`, `ap_dump_table_by_name()`, and `ap_dump_table_from_file()`. The private `ap_dump_table_buffer()` formats one table according to global mode flags.

## Control Flow

Dump paths retrieve or load a table, validate header/length, optionally verify checksum, then either print a summary, write a binary table file, or emit an acpixtract-compatible ASCII hex dump. Multi-table paths iterate until `AE_LIMIT` or `AP_MAX_ACPI_FILES`.

## Dependencies

It depends on ACPICA checksum, RSDP, table header, name, and dump-buffer helpers, plus Linux table service APIs such as `acpi_os_get_table_by_index()`.

## Integration Points

This is the central execution layer called by `apmain.c` after command-line options are converted into deferred actions.

## Risks

Malformed firmware tables can advertise invalid lengths or bad checksums. The named-table path maps friendly names such as FADT and MADT to canonical signatures, which must remain aligned with ACPICA conventions.

## Test and Build Signals

Signals include readable summary output, valid binary table files, acpixtract-compatible text dumps, correct handling of repeated SSDTs, and graceful failures for bad addresses or malformed input files.
