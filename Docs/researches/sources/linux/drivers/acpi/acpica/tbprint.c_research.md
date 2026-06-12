# Research: sources/linux/drivers/acpi/acpica/tbprint.c

## Purpose
`tbprint.c` formats ACPI table headers for diagnostics. It sanitizes printable fields before logging so corrupt firmware strings do not inject unreadable output.

## Important APIs/data structures
- `acpi_tb_print_table_header()` is the public reporting function.
- `acpi_tb_fix_string()` replaces non-printable bytes with `?`.
- `acpi_tb_cleanup_table_header()` copies a standard `struct acpi_table_header` and repairs all textual subfields.
- The function handles three special layouts: FACS, RSDP, and CDAT.

## Control flow
`acpi_tb_print_table_header()` branches on table form:
- FACS: logs only signature, address, and length because FACS lacks the common header fields.
- RSDP: treats the input as `struct acpi_table_rsdp`, repairs its OEM ID, and prints revision/length without assuming a standard header.
- CDAT: if `acpi_gbl_CDAT` is set and the signature is not a valid nameseg, it prints CDAT-specific length handling.
- Standard tables: sanitizes a local header copy and prints signature, address, length, revision, OEM fields, and ASL compiler metadata.

The GCC diagnostic pragmas show that this file intentionally suppresses string-overread warnings around union-style table-header interpretation.

## Dependencies
- Uses `accommon.h`, `actables.h`, and `acutils.h`.
- Depends on `acpi_ut_valid_nameseg()` for the CDAT/nonstandard-header path.
- Uses logging macros such as `ACPI_INFO`.
- Reads global `acpi_gbl_CDAT` to decide CDAT formatting behavior.

## Integration points
This file is a shared diagnostic utility used during table parsing, installation, and corruption reporting. It sits on the boundary between low-level table manager state and human-readable firmware diagnostics.

## Risks
- The function assumes callers pass the correct physical layout for the table kind being printed. Incorrect caller classification would produce misleading logs.
- Sanitization is presentation-only; it hides bad bytes in logs but does not repair backing metadata.
- CDAT handling is gated by a global flag plus invalid signature detection, which is specialized and easy to miss when diagnosing new table forms.

## Test/build signals
No direct tests exist here. Runtime signals are the formatted `ACPI_INFO` lines emitted by callers. Build signals include the guarded GCC pragmas for newer compiler versions and the presence of table-kind macros such as `ACPI_SIG_FACS`, `ACPI_SIG_CDAT`, and `ACPI_VALIDATE_RSDP_SIG`.
