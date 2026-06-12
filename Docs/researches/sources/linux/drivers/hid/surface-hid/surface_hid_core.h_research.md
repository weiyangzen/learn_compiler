# Research: sources/linux/drivers/hid/surface-hid/surface_hid_core.h

## Purpose
`surface_hid_core.h` defines the shared data model and API used by Surface Aggregator HID transports and their common core.

## Important APIs/Data Structures
`enum surface_hid_descriptor_entry` names descriptor entries for HID descriptor, report descriptor, and attributes. `struct surface_hid_descriptor` mirrors the 9-byte HID descriptor expected from SSAM transports. `struct surface_hid_attributes` stores vendor, product, version, and reserved bytes in a 32-byte packed record. `struct surface_hid_device_ops` defines transport-specific callbacks for descriptor access and output/feature reports. `struct surface_hid_device` combines Linux device, SSAM controller, SSAM UID, descriptors, notifier, HID device pointer, and ops.

## Control Flow
Transport drivers fill `struct surface_hid_device`, set the ops and notifier, then call `surface_hid_device_add()`. The core later uses the ops during HID parse and raw request paths. Removal calls `surface_hid_device_destroy()`.

## Dependencies
The header includes HID, PM, types, SSAM controller, and SSAM device headers. Packed structures rely on fixed-size little-endian fields and static assertions to enforce wire layout.

## Integration Points
This is the shared contract between `surface_hid_core.c`, `surface_hid.c`, and `surface_kbd.c`. It also exposes `surface_hid_pm_ops` for both transport driver structs.

## Risks
The packed descriptor and attribute structures must match firmware protocol exactly. The ops table does not include optional capability flags, so unsupported operations are represented by callback behavior rather than static metadata. `struct surface_hid_device` exposes mutable fields to transports and core code.

## Test/Build Signals
Compile-time static assertions verify descriptor and attribute sizes. Build signals include successful shared inclusion across the three Surface HID source files. Runtime validation should confirm descriptor parsing, HID device identity fields, notifier dispatch, and PM ops work for both generic and legacy keyboard transports.
