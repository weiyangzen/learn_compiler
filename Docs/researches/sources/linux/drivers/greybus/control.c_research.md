# Research: sources/linux/drivers/greybus/control.c

## Purpose

This file implements the Greybus control protocol device and operations. The control connection negotiates protocol version, retrieves manifests and bundle versions, sends CPort lifecycle messages, handles bundle/interface power-management commands, and exposes control metadata through the device model.

## Important APIs/Data Structures

- `GB_CONTROL_VERSION_MAJOR` and `GB_CONTROL_VERSION_MINOR` define the highest supported control protocol version.
- Version helpers include `gb_control_get_version()` and `gb_control_get_bundle_versions()`.
- Manifest helpers are `gb_control_get_manifest_size_operation()` and `gb_control_get_manifest_operation()`.
- CPort lifecycle helpers send connected, disconnected, disconnecting, and mode-switch operations.
- Bundle PM APIs include suspend, resume, deactivate, and activate with status mapping.
- Interface PM APIs include suspend prepare, deactivate prepare, and hibernate abort.
- Device APIs include `gb_control_create()`, `gb_control_enable()`, `gb_control_disable()`, suspend/resume, add/delete, get/put, and mode-switch prepare/complete.
- Sysfs exposes `vendor_string` and `product_string`.

## Control Flow

- `gb_control_create()` allocates a control object, creates a TX-only control connection, initializes the device, names it, and stores control as connection data.
- `gb_control_enable()` enables TX on the control connection, performs version negotiation, and sets feature booleans for bundle version and bundle activate support.
- Manifest and lifecycle functions send synchronous Greybus operations with typed request/response payloads.
- Disconnecting and mode-switch operations create core operations explicitly, send them synchronously, and release operation references.
- Bundle and interface PM helpers send requests, check remote status bytes, and map non-OK statuses to Linux errors.
- Release destroys the control connection and frees strings and the control object.

## Dependencies

- Greybus operation and connection APIs.
- Greybus protocol request/response structures and operation type constants from `<linux/greybus.h>`.
- Linux device model, sysfs attributes, module/kernel helpers, and memory allocation.

## Integration Points

- Interface bring-up creates and enables the control device before manifest and bundle discovery.
- `connection.c` uses control operations to notify remote interfaces about CPort connection and disconnection.
- `bundle.c` runtime PM uses bundle suspend/resume control operations.
- Interface power-management code uses interface prepare/abort operations.

## Risks

- Feature detection for bundle activate uses an interface quirk rather than protocol version, as noted by the FIXME.
- Control enable leaves the connection disabled on version-negotiation failure, so callers must handle partial setup.
- Vendor/product sysfs strings assume optional strings are valid C strings when present; release frees them unconditionally.
- Remote status mapping collapses several failure causes to generic Linux errors.

## Test/Build Signals

- Greybus core build validates protocol structure names and operation constants.
- Device registration should create a `.ctrl` device with vendor/product sysfs attributes.
- Runtime logs should show negotiated control protocol version.
- Integration tests should cover version mismatch, manifest retrieval, bundle PM status mapping, disconnecting/mode-switch operations, and forced disable when an interface is already disconnected.
