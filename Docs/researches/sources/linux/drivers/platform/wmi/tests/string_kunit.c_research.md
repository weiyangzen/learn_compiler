# Research: sources/linux/drivers/platform/wmi/tests/string_kunit.c

## Purpose
This KUnit suite validates public WMI UTF-16LE string conversion helpers in `string.c`.

## Important APIs/data structures
The main parameter structure is `struct wmi_string_param`, which pairs a `struct wmi_string` buffer with its expected UTF-8 bytes. Fixtures cover ASCII, special non-ASCII characters, surrogate-pair input, padded WMI strings, oversized WMI strings whose length field truncates visible data, and invalid UTF-8/UTF-16 cases.

## Control flow
Parameterized tests convert WMI strings to UTF-8 and UTF-8 to WMI strings, checking return lengths and byte equality. Dedicated tests verify padded WMI input stops at NUL, UTF-8 input with embedded padding is converted to the canonical WMI string, oversized WMI input respects the length field, oversized UTF-8 input truncates to available WMI storage, invalid UTF-16 is ignored into the expected shorter UTF-8 result, and invalid UTF-8 conversion returns `-EINVAL`.

## Dependencies
The file depends on KUnit, WMI public string structures and helpers, slab allocation, string helpers, and endian macros.

## Integration points
It is built by `tests/Makefile` under `CONFIG_ACPI_WMI_STRING_KUNIT_TEST` and covers exported helpers available to WMI client drivers.

## Risks
The expected behavior around invalid UTF-16 is permissive because the conversion helper ignores invalid UTF-16 code units. Tests include non-ASCII and surrogate-pair literals, so source encoding handling matters for maintainers and tooling.

## Test/build signals
The suite name is `wmi_string`. Passing tests signal correct length accounting, terminator behavior, truncation behavior, and error handling for invalid UTF-8 input.
