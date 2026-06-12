# Research: sources/linux/drivers/firmware/efi/apple-properties.c

## Purpose
This file imports Apple EFI device properties passed by the boot stub via x86 `setup_data`, maps each EFI device path to an instantiated Linux device, converts firmware key/value records into Linux software-node properties, and attaches them to devices on Apple Macs.

## Important APIs/Data Structures
The firmware payload is modeled as `struct properties_header` containing a version, total length, device count, and variable-length `struct dev_header` records. Each device record contains an EFI device path followed by length-prefixed UCS-2 property names and values. `unmarshal_key_value_pairs()` creates `struct property_entry` arrays, and `unmarshal_devices()` calls `efi_get_device_by_path()`.

## Control Flow
`fs_initcall(map_properties)` exits unless `x86_apple_machine` is true. It walks `boot_params.hdr.setup_data` until it finds `SETUP_APPLE_PROPERTIES`, maps the payload, validates version and length, unmarshals device records, assigns software nodes, clears the consumed payload length, unmaps it, and frees the payload memory with memblock.

## Dependencies
Dependencies include x86 setup data, Apple platform detection, EFI device-path parsing, UCS-2 conversion, property/software-node APIs, memblock, and managed device property support.

## Integration Points
The file integrates the EFI stub handoff with Linux device properties. Downstream Apple hardware drivers can call `device_property_read_u8_array()` or `device_property_present()` to consume Thunderbolt ROMs, GPU data, and related platform-specific properties.

## Risks
The payload is variable-length and firmware-controlled, so length checks are essential. Device paths only work after corresponding devices exist, which is why the code runs at `fs_initcall`. Key allocation and cleanup must match `PROPERTY_ENTRY_*` ownership. Dumping properties can expose firmware data in logs when `dump_apple_properties` is used.

## Test/Build Signals
Build requires `CONFIG_APPLE_PROPERTIES`, `CONFIG_EFI_STUB`, x86, `EFI_DEV_PATH_PARSER`, and `UCS2_STRING`. Runtime signals are `assigning N device properties` messages on Apple Macs, absence of parse errors, and visible software-node properties on target devices.
