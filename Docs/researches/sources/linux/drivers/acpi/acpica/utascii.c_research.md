# Research: sources/linux/drivers/acpi/acpica/utascii.c

## Purpose
`utascii.c` provides small ASCII-validation helpers used across ACPICA for namesegs, table signatures, and printable string repair.

## Important APIs/data structures
- `acpi_ut_valid_nameseg()` validates a 4-byte ACPI nameseg or signature by checking each character with `acpi_ut_valid_name_char()`.
- `acpi_ut_valid_name_char()` accepts uppercase letters, digits, underscore, and a special trailing `!` case for ASF! tables.
- `acpi_ut_check_and_repair_ascii()` copies a string into a repair buffer and replaces non-printable bytes with spaces.

## Control flow
`acpi_ut_valid_nameseg()` is a simple four-iteration check over `ACPI_NAMESEG_SIZE`. `acpi_ut_valid_name_char()` encodes the ACPI naming rules directly, with the explicit exception for `!` in position 3. `acpi_ut_check_and_repair_ascii()` copies bytes one at a time, stopping early on NUL and converting non-printable bytes through `isprint()`.

## Dependencies
- Includes `accommon.h` and relies on standard C character predicates such as `isprint`.
- Used by table code (`tbfind.c`, `tbprint.c`) and likely namespace validation paths elsewhere.

## Integration points
These helpers sit beneath table lookup, log sanitization, and namespace-name validation. The ASF! exception is significant because it prevents over-strict rejection of a known firmware table signature.

## Risks
- `acpi_ut_valid_name_char()` only accepts uppercase alphabetics; lowercase firmware signatures would be rejected rather than normalized.
- `acpi_ut_check_and_repair_ascii()` writes into a caller-provided buffer without appending a terminator when the source fully fills `count`, so safe buffer sizing remains the caller's responsibility.

## Test/build signals
There are no tests in the source. Runtime behavior is usually visible indirectly through validation failures such as `AE_BAD_SIGNATURE` or through repaired strings appearing in logs rather than raw corrupt bytes.
