# Research: sources/linux/drivers/acpi/acpica/utexcep.c

## Purpose
Translates `acpi_status` values into stable human-readable exception names and validates that a status code belongs to a known ACPICA exception class.

## Important APIs/data structures
- `acpi_format_exception(status)` returns an exception name string or `"UNKNOWN_STATUS_CODE"`.
- `acpi_ut_validate_exception(status)` decodes the status class and subcode into a `struct acpi_exception_info`.
- Uses global exception tables: `acpi_gbl_exception_names_env`, `..._pgm`, `..._tbl`, `..._aml`, `..._ctrl`.

## Control flow
`acpi_format_exception()` is a thin wrapper: call `acpi_ut_validate_exception()`, log an error if the code is unknown, and return either the validated name or the fallback string. `acpi_ut_validate_exception()` strips off `AE_CODE_MASK`, switches on the encoded status class, bounds-checks the subcode against the class-specific max constant, and returns the selected exception-table entry only if both the slot and its `name` field are non-NULL.

## Dependencies
- Exception table definitions enabled through `ACPI_DEFINE_EXCEPTION_TABLE`.
- Logging macros for the unknown-code path.
- Shared ACPICA status-code constants/macros from core headers.

## Integration points
This is the canonical formatter used by debug, error, and method-evaluation code across ACPICA, including `utdebug.c`, `uterror.c`, and `uteval.c`.

## Risks
- Any mismatch between status-code encoding and the exception tables would misreport errors globally.
- Unknown codes are tolerated and formatted, which is useful operationally but can mask upstream enum drift if not watched.

## Test/build signals
- Exported symbol shows this is a public formatting API.
- Good tests: one known code from each class, boundary max-subcode values, and an unknown encoded status.
