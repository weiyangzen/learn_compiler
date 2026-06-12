# Research: sources/linux/include/linux/transport_class.h

## Purpose
This header declares the generic transport-class abstraction used by device subsystems to attach transport-specific attributes and lifecycle operations to devices.

## Important APIs/data structures
- `struct transport_class` wraps a `struct class` and setup/configure/remove callbacks.
- `struct anon_transport_class` combines a transport class with an attribute container for anonymous classes.
- `struct transport_container` holds an attribute container plus optional statistics and encryption attribute groups.
- Helper macros declare transport classes and convert from class/container objects.
- Lifecycle APIs include setup, add, configure, remove, destroy, register, and unregister helpers.

## Control flow
A subsystem registers a transport class/container, sets up a device, adds and configures transport attributes, then removes and destroys the transport attachment during device teardown. Inline register/unregister helpers compose the setup/add and remove/destroy phases.

## Dependencies
The header includes device, bug, and attribute-container APIs. It relies on the driver core and sysfs attribute-container logic for object matching and attribute creation.

## Integration points
It integrates with SCSI and other transport-oriented subsystems that expose per-device transport attributes through the driver model.

## Risks
Lifecycle ordering matters: failing after setup requires destroy, and unregister must remove before destroy. Attribute container registration failures call `BUG()` in the inline helper, so invalid setup is severe.

## Test/build signals
Signals include class/container registration, sysfs attribute visibility on devices, clean add/remove cycles, and teardown without leaked attributes or devices.
