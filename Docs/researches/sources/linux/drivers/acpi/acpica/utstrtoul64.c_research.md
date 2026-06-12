# Research: sources/linux/drivers/acpi/acpica/utstrtoul64.c

## Purpose
This file defines ACPICA's top-level string-to-integer conversion policies for full 64-bit conversion, runtime implicit conversion, and runtime explicit conversion. It sits above the digit-processing helpers and encodes the ACPI-spec differences between compiler-style strict parsing and interpreter-style permissive parsing.

## Important APIs/Data Structures
The three key APIs are `acpi_ut_strtoul64()`, `acpi_ut_implicit_strtoul64()`, and `acpi_ut_explicit_strtoul64()`. They share lower-level helpers from `utstrsuppt` for whitespace/prefix stripping and base-specific conversion, and they temporarily consult or override `acpi_gbl_integer_bit_width`.

## Control Flow
`acpi_ut_strtoul64()` trims whitespace, auto-detects hex or octal prefixes, strips leading zeros, forces the global width to 64 bits for the duration of the conversion, and returns overflow status to the caller. `acpi_ut_implicit_strtoul64()` implements AML implicit conversion rules by always treating the input as hexadecimal, allowing an optional `0x` prefix as an ACPICA extension, and ignoring overflow/errors by returning the truncated accumulated value. `acpi_ut_explicit_strtoul64()` applies the AML `to_integer` rules, accepting decimal by default or hexadecimal with `0x`, again truncating on overflow rather than reporting failure.

## Dependencies
The code depends directly on `utstrsuppt` conversion helpers and on ACPICA global integer-width state. Its semantics are shaped by build/use context: compiler users want overflow diagnostics, while runtime AML users want spec-compatible best-effort conversion.

## Integration Points
This module is consumed by iASL parsers, interpreter conversion paths, debugger command parsing, table dump tools, and repair logic for predefined-name return values. It is therefore the policy layer that decides which low-level conversion routine is appropriate for each ACPICA consumer.

## Risks
The temporary override of `acpi_gbl_integer_bit_width` in `acpi_ut_strtoul64()` must always be restored or later conversions would silently operate in the wrong width mode. The split among full, implicit, and explicit conversions is also subtle; using the wrong API would change base-detection and overflow behavior.

## Test/Build Signals
Important checks include empty-string handling, whitespace-only input, octal-versus-decimal disambiguation, acceptance of `0x` in implicit mode as an ACPICA extension, and restoration of global width after full conversion. Boundary tests around 32-bit and 64-bit maximum values are especially relevant.
