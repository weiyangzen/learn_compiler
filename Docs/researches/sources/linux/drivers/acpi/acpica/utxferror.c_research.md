# Research: sources/linux/drivers/acpi/acpica/utxferror.c

## Purpose
This file implements ACPICA's exported error, warning, info, and firmware-error printing interfaces. It centralizes message prefixes, status formatting, and redirection hooks so the same reporting conventions are used by both in-kernel ACPICA and ACPICA user tools.

## Important APIs/Data Structures
The exported routines are `acpi_error()`, `acpi_exception()`, `acpi_warning()`, `acpi_info()`, `acpi_bios_error()`, `acpi_bios_exception()`, and `acpi_bios_warning()`. There are no custom data structures; the file wraps variadic formatting and ACPICA message macros such as `ACPI_MSG_ERROR` and `ACPI_MSG_BIOS_ERROR`.

## Control Flow
Each function begins the message redirection region, prints the appropriate standardized prefix, emits either the formatted text alone or the formatted text preceded by a decoded `acpi_status`, appends the standard ACPICA suffix when applicable, and ends the redirection region. The exception variants special-case `AE_OK` so they do not print a redundant exception name for success statuses.

## Dependencies
The implementation depends on ACPICA message-prefix/suffix macros, `acpi_os_printf()`, `acpi_os_vprintf()`, and `acpi_format_exception()`. The entire file is removed if `ACPI_NO_ERROR_MESSAGES` is defined.

## Integration Points
All ACPICA subsystems and tools can route their user-visible diagnostics through these exported wrappers rather than open-coding prefixes and status formatting. The distinction between generic and BIOS-specific message families lets firmware-originated defects be labeled separately from ACPICA internal errors.

## Risks
This is a diagnostics-only module, but incorrect prefixes or status formatting would make debugging firmware and ACPICA failures materially harder. Because these APIs are variadic and exported, misuse by callers would surface as malformed logs rather than compile-time type errors.

## Test/Build Signals
The main build signal is `ACPI_NO_ERROR_MESSAGES`. Good runtime checks include correct prefix selection for each API, proper decoded-status insertion for failing exception calls, omission of the status name for success exceptions, and expected line termination differences between `acpi_info()` and the suffix-based APIs.
