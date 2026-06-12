# Research: sources/linux/drivers/platform/wmi/marshalling.c

## Purpose
This file converts between ACPICA objects and the Linux `struct wmi_buffer` representation used by the newer WMI APIs, and converts WMI UTF-16LE strings into ACPI ASCII strings for string-based WMI calls.

## Important APIs/data structures
`wmi_unmarshal_acpi_object()` is the main ACPI-object to WMI-buffer converter. `wmi_marshal_string()` converts a `struct wmi_buffer` containing a WMI string into an `acpi_buffer`. Helpers compute aligned lengths and transform integers, strings, buffers, and single-level packages. `struct wmi_string` from the WMI public header is the packed UTF-16LE string representation.

## Control flow
Length computation first walks either a single ACPI object or a package's immediate elements and applies per-type size/alignment rules: integers become little-endian 32-bit values, ACPI strings become WMI strings with UTF-16LE characters and a terminating NUL, and ACPI buffers are copied unchanged. `wmi_unmarshal_acpi_object()` rejects unsupported types or too-small results, rounds allocation for 8-byte alignment when needed, allocates zeroed memory, transforms the object, and returns buffer length/data. `wmi_marshal_string()` validates the WMI string header and length, requires even byte length, allocates an ASCII string, rejects non-ASCII UTF-16 code units, stops at the first NUL, and returns an ACPI buffer the caller must free.

## Dependencies
The code depends on ACPI object types, WMI buffer/string definitions, alignment helpers, overflow-safe size helpers, endian helpers, allocation APIs, and KUnit visibility macros.

## Integration points
`core.c` uses these helpers for `wmidev_invoke_method()`, `wmidev_invoke_procedure()`, `wmidev_query_block()`, `wmidev_set_block()`, and `notify_new` event delivery. `tests/marshalling_kunit.c` directly covers the helpers through `EXPORT_SYMBOL_IF_KUNIT`.

## Risks
Only top-level packages of simple objects are supported; nested packages and other ACPI object types are rejected. ACPI integers are intentionally truncated to 32 bits for WMI compatibility. String conversion only accepts ASCII when marshalling to ACPI strings. Length arithmetic must avoid overflow and preserve alignment, especially for 64-bit WMI consumers expecting 8-byte-aligned data.

## Test/build signals
KUnit tests cover integer/string/buffer/package transforms, alignment, invalid ACPI types, undersized minimum result checks, padded strings, oversized headers, odd UTF-16 lengths, and non-ASCII rejection. Build requires the WMI core object to include this file through `wmi-y`.
