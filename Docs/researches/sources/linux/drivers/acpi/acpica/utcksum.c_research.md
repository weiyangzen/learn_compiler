# Research: sources/linux/drivers/acpi/acpica/utcksum.c

## Purpose
`utcksum.c` verifies and generates ACPI table checksums. It is described as application-level code, but the routines themselves are generic checksum helpers for standard ACPICA table formats.

## Important APIs/data structures
- `acpi_ut_verify_checksum()` validates standard ACPI table headers, skipping FACS and S3PT because they do not carry the normal header/checksum scheme.
- `acpi_ut_verify_cdat_checksum()` performs similar validation for `struct acpi_table_cdat`.
- `acpi_ut_generate_checksum()` computes the byte that would make the table sum to zero.
- `acpi_ut_checksum()` performs the raw 8-bit circular sum across a buffer.

## Control flow
Verification uses `acpi_ut_generate_checksum()` rather than recomputing by hand. For normal tables, the code ignores the caller-supplied `length` and trusts `table->length`, then compares the generated checksum against `table->checksum`. On mismatch it emits a BIOS warning and returns `AE_BAD_CHECKSUM` only when `ACPI_CHECKSUM_ABORT` is configured.

CDAT validation is similar but uses the CDAT-specific structure and stores the computed checksum back into the table before returning.

## Dependencies
- Includes `accommon.h` and `acutils.h`.
- Uses signature macros such as `ACPI_SIG_S3PT` and `ACPI_SIG_FACS`.
- References global `acpi_gbl_CDAT` for CDAT warning messages.

## Integration points
This file is a shared validation utility for root-table parsing, FADT handling, and any tool or runtime path that needs to confirm table integrity. Its nonfatal default behavior is important because several table-management paths want to continue despite checksum problems.

## Risks
- `acpi_ut_verify_checksum()` overwrites the input `length` parameter with `table->length`, so callers cannot use it to constrain validation against a shorter mapped window.
- Bad checksum handling is usually warning-only. That improves survivability but can allow later code to rely on firmware already diagnosed as corrupt.
- CDAT verification mutates the table's checksum field, which is fine for a working buffer but means the API is not purely observational.

## Test/build signals
Compile-time option `ACPI_CHECKSUM_ABORT` materially changes return semantics. Runtime signals are BIOS warnings showing the observed and expected checksum bytes. There are no in-file tests.
