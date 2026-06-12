# Research: sources/linux/lib/fw_table.c

## Purpose

This file provides shared parsing support for ACPI and ACPI-like firmware tables. It abstracts table/subtable header differences, walks subtables safely by length fields, dispatches matching entries to caller-provided handlers, and exposes a CDAT-specific wrapper.

## Important APIs/Data Structures

- `enum acpi_subtable_type` distinguishes common ACPI, HMAT, PRMT, CEDT, and CDAT subtable layouts.
- `struct acpi_subtable_entry` couples a `union acpi_subtable_headers *` with its resolved type.
- `acpi_parse_entries_array()` is the main parser: it receives table ID, root table size, header pointer, optional maximum length, handler array, handler count, and max entries.
- `cdat_table_parse()` builds a one-entry `acpi_subtable_proc` and invokes `acpi_parse_entries_array()` for `ACPI_SIG_CDAT`.
- Internal helpers extract entry type, entry length, subtable header size, table length, and choose whether `handler` or `handler_arg` should be called.

## Control Flow

The parser first resolves the table family from the four-character ID and reads the total table length, using little-endian conversion for CDAT. If `max_length` is nonzero and smaller, it caps the parse window. It starts at `table_header + table_size`, then loops while another minimum subtable header fits before `table_end`. For each entry it searches the handler array for a matching subtable ID, calls the handler if still under `max_entries`, updates counts, then advances by the subtable length. A zero entry length is rejected to avoid an infinite loop. After the loop, it warns if extra matching entries were counted beyond `max_entries`.

## Dependencies

- Depends on ACPI and firmware table type definitions from `<linux/acpi.h>` and `<linux/fw_table.h>`.
- Uses `<linux/init.h>` annotations through `__init_or_fwtbl_lib` and export macro `EXPORT_SYMBOL_FWTBL_LIB`.
- Uses endian conversion for CDAT length fields.

## Integration Points

- Firmware table consumers provide `struct acpi_subtable_proc` entries with IDs and callbacks.
- CDAT consumers call `cdat_table_parse()` with an `enum acpi_cdat_type` and argument-aware handler.
- Error and warning messages are emitted with table signature and entry ID, giving firmware parsing diagnostics during boot or firmware-table library use.

## Risks

- The loop condition only verifies that a minimal subtable header fits; malformed length fields can still point beyond the table unless handlers validate their own payload needs.
- `proc->id` is used in diagnostics even though the matching handler may not be `proc[0]`, so messages can be less precise for multi-handler arrays.
- Handler return values are collapsed to `-EINVAL`, losing callback-specific error detail.
- Correctness depends on the table ID matching the actual header layout; using the wrong ID changes type and length interpretation.

## Test/Build Signals

- Build signals are successful compilation of ACPI/CDAT table consumers against exported `cdat_table_parse()`.
- Runtime signals include handler counts, parser return count, `-EINVAL` for invalid zero-length subtables or failed handlers, and `-ENODEV`/other values only if future call sites add them.
- No in-file unit test exists; validation is typically firmware-table parsing on known ACPI/CDAT fixtures.
