# Research: sources/linux/drivers/hid/surface-hid/surface_hid.c

## Purpose
`surface_hid.c` implements the generic SSAM HID transport for newer Microsoft Surface devices. It adapts SSAM HID/TC commands and events to the shared `surface_hid_core` HID low-level driver.

## Important APIs/Data Structures
`struct surface_hid_buffer_slice` describes chunked descriptor transfers with entry, offset, length, end flag, and data. `enum surface_hid_cid` defines SSAM command IDs for output reports, feature get/set, and descriptors. The file fills `struct surface_hid_device_ops` with descriptor, output report, get feature report, and set feature report functions.

## Control Flow
`surface_hid_probe()` allocates `struct surface_hid_device`, copies SSAM controller/UID data, configures an event notifier for strict matching, assigns ops, stores drvdata, and calls `surface_hid_device_add()`. Descriptor reads loop over 128-byte SSAM payloads until the requested descriptor length is filled, validating returned offset and length to avoid corrupt copies. Output and feature report requests translate HID report operations into synchronous SSAM requests. Input events with command ID 0 are passed to `hid_input_report()`.

## Dependencies
The file depends on HID core APIs, unaligned endian helpers, SSAM controller/device APIs, and `surface_hid_core.h`. It uses `ssam_retry()` around synchronous SSAM request helpers.

## Integration Points
The driver registers as an `ssam_device_driver` matching `SSAM_SDEV(HID, ANY, SSAM_SSH_IID_ANY, 0x00)`. It delegates common HID device creation, parsing, raw requests, notifier registration, and PM behavior to `surface_hid_core.c`.

## Risks
Descriptor slicing trusts firmware to return consistent offset/length/end fields, with protocol checks for overlong slices but still depends on exact descriptor length. `ssam_hid_set_raw_report()` writes the report ID into `buf[0]`, so callers must pass mutable buffers with space for the ID. Event handling only accepts command ID 0, so protocol changes require updates.

## Test/Build Signals
Build requires `CONFIG_SURFACE_HID` and SSAM registry support. Runtime signals include descriptor length/protocol errors, SSAM request failures, successful HID registration, input report delivery, and working output/feature report requests on Surface Laptop 3, Book 3, or later supported devices.
