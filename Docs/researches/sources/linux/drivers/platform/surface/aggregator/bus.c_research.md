# Research: sources/linux/drivers/platform/surface/aggregator/bus.c

## Purpose
`bus.c` implements the Surface Aggregator client device bus. It provides the `surface_aggregator` bus type, SSAM client device allocation/registration/removal, driver matching, modalias generation, and firmware-node based client instantiation.

## Important APIs and Data Structures
- `ssam_device_type` defines release, uevent, and default sysfs groups for SSAM devices.
- `ssam_device_alloc()`, `ssam_device_add()`, and `ssam_device_remove()` manage client device lifecycle.
- `ssam_device_id_match()`, `ssam_device_get_match()`, and `ssam_device_get_match_data()` implement UID-to-driver ID matching.
- `__ssam_device_driver_register()` and `ssam_device_driver_unregister()` register SSAM client drivers on the bus.
- `ssam_bus_type` defines `.name = "surface_aggregator"`, `.match`, `.probe`, and `.remove`.
- `__ssam_register_clients()` and `ssam_remove_clients()` create/remove devices from firmware child nodes named like `ssam:dd:cc:tt:ii:ff`.

## Control Flow
Device allocation initializes a normal Linux `struct device`, assigns the SSAM bus/type, parent, controller reference, UID, and generated name. `ssam_device_add()` takes the controller state lock and only registers the device if the controller is `SSAM_CONTROLLER_STARTED`. Bus matching compares device UID fields against each driver match table, respecting target/instance/function match flags. Firmware registration walks child nodes, parses SSAM UIDs from node names, allocates devices, attaches fwnodes, and rolls back by removing clients on failure.

## Dependencies
- Linux device core, fwnode/property APIs, OF helpers, and slab allocation.
- Public SSAM controller/device headers: `<linux/surface_aggregator/controller.h>` and `<linux/surface_aggregator/device.h>`.
- Local `bus.h` and `controller.h` for registration and controller state locking.

## Integration Points
- `core.c` calls `ssam_bus_register()` during module init and `ssam_bus_unregister()` during exit.
- SSAM registry/hub/client drivers use the exported allocation, registration, driver, and matching helpers.
- Controller lifetime is tied to device lifetime through `ssam_controller_get()` and release-time `ssam_controller_put()`.
- Module autoloading uses modalias strings formatted as `ssam:d..c..t..i..f..`.

## Risks
- Client devices must not outlive the controller; `ssam_device_add()` documents parent and removal ordering requirements.
- UID parsing relies on firmware node names with a strict `ssam:` prefix and five hex byte fields.
- Driver registration forces asynchronous probe so probe code must tolerate asynchronous ordering.
- If a parent other than the controller is used, callers must enforce removal before controller shutdown.

## Test and Build Signals
- Building with `CONFIG_SURFACE_AGGREGATOR_BUS=y` validates exports and bus type registration.
- Runtime sysfs should expose device modalias attributes for SSAM devices.
- Module autoload can be tested from the generated `MODALIAS=ssam:...` uevent.
- Firmware-node client registration should either instantiate matching children or ignore non-SSAM nodes with `-ENODEV`.
