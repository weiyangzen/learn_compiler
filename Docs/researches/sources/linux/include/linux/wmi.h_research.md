# Research: sources/linux/include/linux/wmi.h

## Purpose
This header declares the ACPI WMI driver-core interface. It defines WMI device and driver structures, buffer/string helpers, method/block evaluation APIs, event notification callbacks, and registration macros.

## Important APIs/data structures
- `struct wmi_device` embeds `struct device` and records whether Set Control Method is supported.
- `to_wmi_device()` and `to_wmi_driver()` perform container casts.
- `struct wmi_buffer` carries byte buffer length and pointer.
- `struct wmi_string` represents packed UTF-16LE WMI strings.
- String helpers convert between WMI UTF-16LE strings and UTF-8.
- Device APIs include method invocation, procedure invocation, block query/set, ACPI evaluate wrappers, raw block query/set, and instance count.
- `struct wmi_driver` embeds `device_driver`, has a GUID id table, event sizing/singleton controls, and probe/remove/shutdown/notify callbacks.
- Registration helpers include `__wmi_driver_register()`, `wmi_driver_register()`, unregister, and `module_wmi_driver()`.

## Control flow
The WMI core discovers ACPI WMI GUID blocks and creates `wmi_device` instances. Drivers register an id table, probe matching devices, call method/query/set helpers for ACPI interactions, and receive event callbacks through either deprecated object-based notify or buffer-based `notify_new`.

## Dependencies
The header depends on compiler attributes, device model, ACPI interfaces, module device table definitions, and kernel integer types.

## Integration points
Platform and vendor laptop drivers use this API to bind to ACPI WMI GUIDs. ACPI evaluation paths bridge firmware method/block interfaces to driver callbacks, while the Linux driver model handles matching and lifetime.

## Risks
WMI buffers and minimum event sizes must match firmware-provided layouts. Deprecated `notify` receives raw ACPI objects; new code should prefer aligned `wmi_buffer` events. Singleton behavior is configurable through `no_singleton`, so drivers must handle multiple devices when enabled. UTF-16 string sizes are byte-based and packed.

## Test/build signals
Build with ACPI WMI support and representative WMI drivers. Runtime signals include GUID matching, probe/remove, method invocation with input/output buffers, block query/set, event delivery through `notify_new`, and UTF-8 string conversion.
