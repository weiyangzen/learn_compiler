# Research: sources/linux/drivers/platform/wmi/string.c

## Purpose
This file provides public WMI string conversion helpers between firmware WMI UTF-16LE strings and kernel UTF-8 byte strings.

## Important APIs/data structures
`wmi_string_to_utf8s()` converts `struct wmi_string` to a NUL-terminated UTF-8 buffer. `wmi_string_from_utf8s()` converts a UTF-8 byte string into a NUL-terminated WMI string and updates its little-endian byte length. `struct wmi_string` contains a little-endian 16-bit byte length followed by UTF-16LE code units.

## Control flow
`wmi_string_to_utf8s()` validates that the destination can hold at least a NUL, converts at most the length-indicated UTF-16 code units through `utf16s_to_utf8s()`, and appends a NUL terminator. `wmi_string_from_utf8s()` validates the destination can hold at least one UTF-16 code point, converts through `utf8s_to_utf16s()` leaving room for a NUL, checks the resulting byte length fits in 16 bits, stores the length, and writes the terminator.

## Dependencies
The file depends on NLS conversion helpers, endian conversion, WMI public definitions, compiler type annotations, and export support. `ACPI_WMI` selects `NLS` in Kconfig to support this.

## Integration points
These helpers are exported GPL symbols for WMI client drivers that need to parse or construct WMI strings. KUnit tests in `tests/string_kunit.c` exercise both directions.

## Risks
Callers must supply buffers sized for terminators. Invalid UTF-16 input may be ignored by the NLS conversion path rather than surfaced as an error. The length field is byte-oriented and includes the terminating UTF-16 NUL in the generated WMI string.

## Test/build signals
KUnit covers ASCII, non-ASCII BMP characters, surrogate-pair strings, padded inputs, oversized inputs that should stop at indicated length, invalid UTF-8 conversion failure, and NUL termination behavior.
