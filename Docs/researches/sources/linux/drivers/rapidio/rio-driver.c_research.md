# Research: sources/linux/drivers/rapidio/rio-driver.c

## Purpose
This file integrates RapidIO devices and drivers with the Linux device model. It implements RapidIO device ID matching, driver probe/remove/shutdown dispatch, driver registration helpers, device reference helpers, bus matching, uevent modalias generation, the RapidIO mport class, and registration of the RapidIO bus type.

## Important APIs and Data Structures
- `rio_match_device()` matches `struct rio_device_id` entries against `struct rio_dev` vendor/device and assembly IDs, honoring `RIO_ANY_ID`.
- `rio_dev_get()` and `rio_dev_put()` wrap `get_device()` and `put_device()` for RapidIO devices.
- `rio_register_driver()` and `rio_unregister_driver()` wrap driver-model registration for `struct rio_driver`.
- `rio_attach_device()` assigns `rio_bus_type` to a `struct rio_dev`.
- `rio_mport_class` names the mport class `rapidio_port` and attaches `rio_mport_groups`.
- `rio_bus_type` defines `.match`, `.probe`, `.remove`, `.shutdown`, `.uevent`, device groups, and bus groups.
- `rio_bus_init()` registers the mport class and RapidIO bus at `postcore_initcall` time.

## Control Flow
When a RapidIO driver registers, `rio_register_driver()` fills the embedded `device_driver` name and bus pointer, then calls `driver_register()`. Bus matching calls `rio_match_bus()`, which uses the driver's ID table and `rio_match_device()`. Probe dispatch in `rio_device_probe()` checks that no driver is already bound, requires both an ID table and a probe callback, takes a device reference, calls the driver probe on a matching ID, stores `rdev->driver` on success, and releases the reference on failure. Remove dispatch calls the bound driver's remove callback if present, clears `rdev->driver`, and drops the probe-held reference. Shutdown dispatch calls the bound driver's shutdown callback.

At boot, `rio_bus_init()` registers `rio_mport_class`, then `rio_bus_type`; if bus registration fails, it unregisters the class. Uevents include a RapidIO modalias of the form `rapidio:vVVVVdDDDDavAAA...`, enabling module autoload based on device IDs.

## Dependencies
The file depends on Linux init, module, driver core, RapidIO core headers, RapidIO ID definitions, RapidIO driver wrappers, and internal sysfs group declarations from `rio.h`. Device objects must be initialized by other RapidIO code before they are added to the bus.

## Integration Points
RapidIO hardware and enumeration code call `rio_attach_device()` before adding devices. RapidIO function drivers use `rio_register_driver()` and `rio_unregister_driver()`. The mport cdev driver registers a `class_interface` against `rio_mport_class`. Sysfs integration is supplied through `rio_dev_groups`, `rio_bus_groups`, and `rio_mport_groups`.

## Risks
- `rio_device_probe()` takes a device reference before calling probe and relies on remove to drop it after successful binding.
- Driver matching requires a non-NULL ID table; a driver with only custom probe logic will not bind.
- The match loop stops when both `vid` and `asm_vid` are zero, so ID table sentinel correctness matters.
- `rio_match_bus()` has an oddly formatted `out:` label but returns 0 normally.
- Bus and class registration happen early at postcore init, so failures affect all later RapidIO registration.

## Test and Build Signals
Build signals include exported GPL symbols for driver registration, bus type, and device reference helpers. Runtime tests should register a dummy RapidIO driver and device, verify ID matching and modalias uevents, confirm probe success stores `rdev->driver`, confirm failed probes release references, exercise remove and shutdown callbacks, and verify `rio_mport_class` interfaces attach to mport devices.
