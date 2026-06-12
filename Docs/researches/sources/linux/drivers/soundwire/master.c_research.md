# Research: sources/linux/drivers/soundwire/master.c

## Purpose
`master.c` creates and removes Linux device-model representations of SoundWire master devices. It also exposes master MIPI DisCo properties through sysfs and initializes runtime PM defaults for each master device.

## Important APIs and Data Structures
- `sdw_master_device_add()` allocates and registers `struct sdw_master_device`.
- `sdw_master_device_del()` disables runtime PM and unregisters the device.
- `sdw_master_type` defines the SoundWire master device type and release callback.
- Sysfs attributes expose `revision`, clock-stop modes, clock frequencies/gears, frame defaults, dynamic frame support, and error threshold.
- `struct sdw_bus` links to the created device through `bus->dev` and `bus->md`.

## Control Flow
Adding a master validates the parent, allocates a master object, fills device bus/type/parent/groups/fwnode/name fields, registers it, and on success stores back-pointers from the bus to the device and master object. Runtime PM is configured with a three-second autosuspend delay, marked active, enabled, and immediately idled. Deletion disables runtime PM and unregisters the device, allowing the release callback to free the allocation.

## Dependencies
This file depends on the SoundWire bus type, ACPI/fwnode/device model APIs, sysfs attribute groups, and runtime PM. The property values displayed here are populated elsewhere, typically by MIPI DisCo property readers.

## Integration Points
- Bus setup code calls `sdw_master_device_add()` as part of master registration.
- Sysfs groups are attached directly to the master device.
- Child slave devices use the master device as their parent.
- Runtime PM relationships with child devices affect when the master autosuspends.

## Risks
- Attribute show functions use `sprintf()` and trust property arrays/counts populated by firmware readers.
- `sdw_master_device_del()` assumes a successfully added `bus->md` and `bus->dev`.
- The device name uses controller and link IDs; incorrect bus IDs create confusing sysfs topology.
- Runtime PM is enabled during add, so drivers must be prepared for immediate idle callbacks.

## Test and Build Signals
Runtime signals include a `/sys` device named like `sdw-master-<controller>-<link>`, readable property files, correct parent/child topology, and runtime PM autosuspend after idle. Error-path tests should force `device_register()` failure and verify `put_device()` releases the allocation.
