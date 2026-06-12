# Research: sources/linux/drivers/platform/wmi/tests/marshalling_kunit.c

## Purpose
This KUnit suite validates the internal ACPI-WMI marshalling helpers implemented in `marshalling.c`.

## Important APIs/data structures
Parameterized test data uses `struct wmi_acpi_param`, `struct wmi_string_param`, `struct wmi_invalid_acpi_param`, and `struct wmi_invalid_string_param`. Expected buffers cover integer, string, buffer, simple package, complex package, padded WMI string, and invalid string encodings. Tests call `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()` from `internal.h`.

## Control flow
KUnit array parameters feed valid ACPI objects into `wmi_unmarshal_acpi_object_test()`, which asserts success, 8-byte alignment, exact length, and exact bytes. Invalid ACPI objects are passed to a failure test that expects rejection. Valid WMI string buffers are marshalled to ACPI strings and checked for length and content. Invalid WMI strings are expected to fail. A specific undersized-result test passes a minimum size larger than the produced integer buffer and expects rejection.

## Dependencies
The test depends on KUnit, ACPI object definitions, WMI buffer/string definitions, slab allocation, the WMI internal header, and `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.

## Integration points
It is built by `tests/Makefile` under `CONFIG_ACPI_WMI_MARSHALLING_KUNIT_TEST`. It directly verifies helper behavior relied on by WMI core query, method, set, and event paths.

## Risks
The test data encodes exact alignment padding and little-endian byte order, so helper changes must intentionally update expected buffers. Coverage is strong for simple and package values, but it does not exercise every possible ACPI object type or allocation failure path.

## Test/build signals
The suite name is `wmi_marshalling`. Passing tests indicate correct byte layout, alignment, minimum-size enforcement, and invalid input rejection for the helper cases represented here.
