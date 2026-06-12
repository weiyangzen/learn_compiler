# Research: sources/linux/drivers/acpi/acpica/utstring.c

## Purpose
This file groups common ACPICA string helpers for debug printing, namespace-name repair, and tool-mode path normalization. It focuses on making potentially invalid firmware strings readable and safe to report.

## Important APIs/Data Structures
The main functions are `acpi_ut_print_string()`, `acpi_ut_repair_name()`, and, in compiler/exec builds, `ut_convert_backslashes()`. There are no custom data structures; the file operates directly on caller-provided strings and global interpreter-slack configuration.

## Control Flow
`acpi_ut_print_string()` emits a quoted representation of a string, translating known control characters and escaping nonprintable bytes as hex while enforcing a maximum visible length. `acpi_ut_repair_name()` special-cases the root node, scans the four-byte ACPI name segment, replaces invalid characters with underscores, and emits either a warning or debug message depending on strictness. `ut_convert_backslashes()` is a straight in-place slash normalizer for tool paths.

## Dependencies
The implementation depends on ACPICA name-character validation helpers, namespace constants such as `ACPI_ROOT_PATHNAME`, and OSL printing. Some functionality is build-gated for compiler or exec-style environments.

## Integration Points
`acpi_ut_repair_name()` sits on the firmware-tolerance boundary for malformed namespace names, allowing ACPICA to continue rather than aborting on bad names. `acpi_ut_print_string()` feeds debug/reporting paths that need escaped printable output for arbitrary AML strings.

## Risks
Name repair intentionally mutates caller memory, so callers must provide writable storage and understand that the repaired name may no longer match the original firmware bytes. The decision to repair rather than fail is compatibility-oriented, so overly aggressive character acceptance or replacement would affect namespace readability and debugging.

## Test/Build Signals
Relevant checks include escaping of control/nonprintable bytes, truncation with ellipsis at `max_length`, correct non-warning behavior for the root pathname, and warning/debug selection when invalid name characters are repaired under strict versus slack interpreter modes.
