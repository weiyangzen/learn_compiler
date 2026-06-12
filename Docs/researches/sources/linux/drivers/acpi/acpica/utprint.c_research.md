# Research: sources/linux/drivers/acpi/acpica/utprint.c

## Purpose
This file implements ACPICA's internal formatted-printing routines, including bounded `vsnprintf()` support and application-mode `printf()` wrappers. It gives ACPICA a portable formatting layer without depending on a full host libc implementation.

## Important APIs/Data Structures
Core helpers are `acpi_ut_bound_string_length()`, `acpi_ut_bound_string_output()`, `acpi_ut_put_number()`, `acpi_ut_scan_number()`, `acpi_ut_print_number()`, `acpi_ut_format_number()`, and the public `vsnprintf()`, `snprintf()`, and `sprintf()`. In application builds it also provides `vprintf()`, `printf()`, `vfprintf()`, and `fprintf()`. Formatting state is represented by local flag bits such as `ACPI_FORMAT_ZERO`, `ACPI_FORMAT_LEFT`, and `ACPI_FORMAT_PREFIX`.

## Control Flow
`vsnprintf()` scans the format string character by character, parsing flags, width, precision, and qualifiers before dispatching to string, character, pointer, or integer handling. Numeric conversions funnel through `acpi_ut_format_number()`, which computes sign/prefix/padding decisions, uses `acpi_ut_put_number()` to generate digits in reverse order, and writes the final field into the bounded output buffer one character at a time.

## Dependencies
The code depends on ACPICA integer helpers such as `acpi_ut_divide()` and `acpi_ut_short_multiply()`, global hex-digit tables, and OSL locking/output primitives for the application-only stdout/file wrappers. It also uses ACPICA pointer-difference macros to keep buffer-length arithmetic bounded.

## Integration Points
This module is the formatting backend for ACPICA diagnostics and user-tool output, especially in environments where the project cannot assume a standard libc `printf` family. The application-mode wrappers serialize writes through `acpi_gbl_print_lock` and the shared `acpi_gbl_print_buffer`.

## Risks
Formatting code is easy to get subtly wrong around width, precision, signed conversion, and buffer termination, and any error propagates into diagnostics across the subsystem. The function intentionally implements only a subset of standard `printf`, so callers must not assume unsupported specifiers or libc-identical corner behavior.

## Test/Build Signals
The application-facing wrappers are compiled only under `ACPI_APPLICATION`. Useful validation includes truncation behavior at exact buffer limits, numeric formatting for signed/unsigned/octal/hex/pointer cases, width/precision interaction, and thread-safe serialized output through the application wrappers.
