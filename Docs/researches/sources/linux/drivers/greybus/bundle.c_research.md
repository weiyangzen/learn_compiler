# Research: sources/linux/drivers/greybus/bundle.c

## Purpose

This file implements Greybus bundle device management. A bundle groups one or more Greybus CPorts on an interface, exposes sysfs attributes, participates in runtime PM, and owns its list of connections.

## Important APIs/Data Structures

- Sysfs attributes expose `bundle_class`, `bundle_id`, and writable `state`.
- `greybus_bundle_type` defines the device type, release callback, and PM operations.
- `gb_bundle_create()` allocates and initializes a bundle device.
- `gb_bundle_add()` registers the device with the driver core.
- `gb_bundle_destroy()` removes and releases the device.
- Runtime PM helpers disable/enable all bundle connections or delegate to protocol driver PM callbacks.

## Control Flow

- Creation rejects `BUNDLE_ID_NONE` and duplicate bundle IDs on an interface.
- A bundle is allocated, linked to its interface, initialized as a Greybus bus device, named from the interface and bundle ID, and added to the interface bundle list.
- `gb_bundle_add()` calls `device_add()`.
- Runtime suspend first calls the protocol driver's runtime suspend if present, otherwise disables all connections, then sends a control bundle-suspend operation.
- Runtime resume sends the control bundle-resume operation first, then calls driver resume or re-enables connections.
- Destruction unregisters the device if needed, removes it from the interface list, and drops the device reference; release frees state, CPort descriptors, and the bundle itself.

## Dependencies

- Greybus core types and helpers from `<linux/greybus.h>`.
- Greybus tracepoints from `greybus_trace.h`.
- Greybus control operations for bundle suspend/resume.
- Linux device model, sysfs attributes, lists, and runtime PM.

## Integration Points

- Manifest/interface discovery creates bundles with `gb_bundle_create()` and registers them with `gb_bundle_add()`.
- Protocol drivers bind to Greybus bundle devices on `greybus_bus_type`.
- `connection.c` links bundle-owned connections through `bundle->connections`.
- Userspace can inspect bundle identity and update/read the `state` sysfs attribute.

## Risks

- `state_store()` replaces state with raw user-provided content, including any trailing newline; consumers must tolerate that formatting.
- Runtime PM fallback disables all connections if a driver lacks PM callbacks, which may be too broad for protocols needing custom ordering.
- Duplicate detection assumes serialized bundle initialization as stated in the comment.

## Test/Build Signals

- Greybus core build validates device-type and PM callback signatures.
- Device registration should create sysfs attributes for each bundle.
- Runtime PM tests should observe control suspend/resume operations and connection enable/disable fallback behavior.
- Tracepoints provide lifecycle signals for create, add, destroy, and release.
