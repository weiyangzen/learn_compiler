# Research: sources/linux/drivers/acpi/acpica/utstrsuppt.c

## Purpose
This file implements the low-level digit-processing helpers used by ACPICA string-to-integer conversion paths. It converts octal, decimal, and hexadecimal strings into integers while enforcing 32-bit or 64-bit overflow policy based on the current global integer width.

## Important APIs/Data Structures
Public helpers are `acpi_ut_convert_octal_string()`, `acpi_ut_convert_decimal_string()`, `acpi_ut_convert_hex_string()`, `acpi_ut_remove_leading_zeros()`, `acpi_ut_remove_whitespace()`, `acpi_ut_detect_hex_prefix()`, `acpi_ut_remove_hex_prefix()`, and `acpi_ut_detect_octal_prefix()`. Internal arithmetic helpers `acpi_ut_insert_digit()`, `acpi_ut_strtoul_multiply64()`, and `acpi_ut_strtoul_add64()` are the overflow-sensitive core.

## Control Flow
Each base-specific conversion loops through the input one byte at a time, stops on the first invalid digit, and either tolerates that termination at runtime or emits a compiler-oriented error code when built for iASL. Every accepted digit goes through `acpi_ut_insert_digit()`, which multiplies the accumulated value by the radix, converts the new ASCII digit to binary, adds it in, and returns an overflow status if either step exceeds the configured width.

## Dependencies
This file depends on global integer-width state, shared math helpers from `utmath`, and ASCII conversion helpers like `acpi_ut_ascii_char_to_hex()`. Several result codes are conditioned by compiler builds, so runtime and compiler callers intentionally see different error semantics for malformed input.

## Integration Points
These routines are the arithmetic backend for the higher-level conversion policies implemented in `utstrtoul64.c`. They are also used by compiler and debugger paths that need exact overflow detection rather than the runtime AML "truncate and continue" behavior.

## Risks
Overflow handling is the critical area because it must honor both 64-bit hard limits and the dynamic 32-bit ACPICA integer mode. The mismatch between runtime permissiveness and compiler strictness is intentional, but it means callers must choose the correct entry point for their semantics.

## Test/Build Signals
Good signals include exact-boundary conversions at 32-bit and 64-bit maxima, correct prefix stripping and whitespace skipping, and expected compiler-only error codes for malformed octal/decimal/hex constants. Tests should also verify that overflow is detected before multiplication/addition wrap occurs.
