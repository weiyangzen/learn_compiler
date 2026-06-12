# Research: sources/linux/drivers/platform/wmi/internal.h

## Purpose
This private header declares helper interfaces shared inside the WMI core implementation.

## Important APIs/data structures
It forward-declares `union acpi_object` and `struct wmi_buffer`, then declares `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()`.

## Control flow
There is no runtime control flow in the header. It allows `core.c`, `marshalling.c`, and KUnit tests to share marshalling helper prototypes without exposing them as general public WMI APIs.

## Dependencies
The header depends on the definitions of `union acpi_object`, `struct acpi_buffer`, and `struct wmi_buffer` being available in including translation units.

## Integration points
`core.c` calls these functions for new WMI buffer APIs and `notify_new` event delivery. `marshalling.c` implements the functions. KUnit tests include this header to test internal behavior through KUnit visibility exports.

## Risks
Because this is an internal ABI, changing prototypes requires synchronized updates to the core and tests. The header intentionally does not include heavy ACPI/WMI headers, so including files must provide the needed type definitions.

## Test/build signals
Build failures in WMI core or KUnit tests are the main signal for stale declarations. Successful KUnit linkage confirms the internal prototypes match exported-for-KUnit symbols.
