# Research: sources/linux/drivers/acpi/acpica/tbfind.c

## Purpose
`tbfind.c` provides a focused lookup helper for installed ACPI tables. It searches the root table list for a table matching signature, OEM ID, and OEM table ID, returning the table-list index rather than a mapped table pointer.

## Important APIs/data structures
- `acpi_tb_find_table()` is the only function in the file.
- It validates the 4-byte signature with `acpi_ut_valid_nameseg()`.
- It normalizes search keys into a stack `struct acpi_table_header`, using `ACPI_COPY_NAMESEG()` plus fixed-width `memcpy()` into `oem_id` and `oem_table_id`.
- It searches `acpi_gbl_root_table_list.tables[]` and returns an index through `table_index`.

## Control flow
The function first rejects invalid signatures and overlong OEM strings. It then zero-initializes a local header and copies the caller's search fields into ACPI-sized fixed buffers. With `ACPI_MTX_TABLES` held, it walks `acpi_gbl_root_table_list.current_table_count`.

For each candidate, it first compares the descriptor's cached signature. If the descriptor does not currently have a mapped `pointer`, it calls `acpi_tb_validate_table()` to map/validate it on demand. Once mapped, it compares the actual header signature plus optional OEM ID and OEM table ID filters. Empty filter strings mean "match anything" for that field. On success it returns the table index; otherwise it falls through to `AE_NOT_FOUND`.

## Dependencies
- Depends on `actables.h` table-descriptor definitions and the global root table list.
- Uses utility helpers from `accommon.h` and `utascii.c` (`acpi_ut_valid_nameseg`).
- Uses ACPICA mutex wrappers `acpi_ut_acquire_mutex()` and `acpi_ut_release_mutex()`.
- Calls `acpi_tb_validate_table()` to lazily map tables.

## Integration points
This helper is a read-only query entry point for consumers that want table identity resolution without directly scanning the root list. Returning an index aligns it with other ACPICA APIs such as `acpi_get_table_by_index()` and avoids prematurely deciding pointer lifetime in this layer.

## Risks
- Matching is only as reliable as the mapped table header; if table validation fails, the scan silently skips that entry after unlocking through the common exit path.
- OEM strings are compared using fixed ACPI widths, so callers must understand ACPICA's semantics for short strings and trailing bytes.
- The lookup is serialized by `ACPI_MTX_TABLES`; repeated use on large table sets is simple but not optimized.

## Test/build signals
The file is small and has no embedded tests. Runtime success/failure is mainly visible through return codes and one debug print on match. Relevant build/runtime signals are `AE_BAD_SIGNATURE`, `AE_AML_STRING_LIMIT`, and `AE_NOT_FOUND`, plus deferred validation through `acpi_tb_validate_table()`.
