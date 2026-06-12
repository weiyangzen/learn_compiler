# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-descriptor.c

## Purpose
This driver validates and publishes the Dell WMI descriptor block. Other Dell WMI drivers use it as a gate so they do not bind against invalid or unsupported firmware descriptors.

## Important APIs/data structures
`struct descriptor_priv` stores interface version, WMI buffer size, and hotfix number. A global `descriptor_valid` reports descriptor state, while `wmi_list` and `list_mutex` hold probed descriptor instances. Exported helpers are `dell_wmi_get_descriptor_valid()`, `dell_wmi_get_interface_version()`, `dell_wmi_get_size()`, and `dell_wmi_get_hotfix()`.

## Control flow
The WMI driver binds to `8D9DDCBC-A997-11DA-B012-B622A1EF5492`. Probe queries instance 0 with `wmidev_block_query()`, requires an ACPI buffer of exactly 128 bytes, checks the `"DELL WMI"` signature, records validity, warns on unknown descriptor versions, allocates per-device data, and appends it to the global list. Remove deletes the instance from the list.

## Dependencies
It depends on the WMI bus, ACPI object allocation semantics, module exports, list management, and mutex protection.

## Integration points
`dell-wmi-base` and any other Dell WMI consumer can defer or fail probing based on `dell_wmi_get_descriptor_valid()`, then read descriptor metadata through the exported functions.

## Risks
The exported getters return the first list entry, so multiple descriptor devices are not meaningfully distinguished. The signature check accesses the ACPI object's buffer through string fields, which relies on the union layout but is common in this source.

## Test/build signals
Build signals are exported GPL symbols and a WMI device table alias. Runtime success is descriptor_valid becoming zero after a valid 128-byte buffer and debug output showing version, size, and hotfix values.
