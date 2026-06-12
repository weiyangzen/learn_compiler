# Research: sources/linux/drivers/base/driver.c

## Purpose
`driver.c` centralizes generic `struct device_driver` registration helpers that are not bus-specific. It covers driver registration, sysfs driver attributes, device iteration over bound devices, and driver-override string management.

## Important APIs/Data Structures
Key exports are `driver_set_override()`, `driver_for_each_device()`, `driver_find_device()`, `driver_create_file()`, `driver_remove_file()`, `driver_register()`, and `driver_unregister()`. Iteration uses the driver's private `klist_devices` list and `next_device()` to recover `struct device` objects from klist nodes.

## Control Flow
`driver_register()` verifies the bus is initialized, warns about deprecated use of per-driver probe/remove/shutdown when bus methods exist, rejects duplicate names, delegates to `bus_add_driver()`, publishes driver sysfs groups, emits `KOBJ_ADD`, and extends the deferred-probe timeout window. `driver_unregister()` reverses that by removing groups and unregistering from the bus. Override handling swaps `driver_override` strings under device lock and frees the old value after unlock.

## Dependencies
This file depends on the bus layer for `bus_is_registered()`, `bus_add_driver()`, `bus_remove_driver()`, and `driver_find()`, plus sysfs support and driver-private state initialized elsewhere in the core.

## Integration Points
Every bus-specific driver registration path eventually uses these helpers. User space sees the resulting driver kobjects and optional sysfs files. `dd.c` consumes registered drivers through `driver_attach()` and related probe flows, and deferred probe logic gets nudged here through `deferred_probe_extend_timeout()`.

## Risks
Override strings are easy to misuse because callers control lifetime through generic pointers like `&dev->driver_override`; mixing allocators or custom storage would break the assumptions here. The code also assumes driver-private state (`drv->p`) exists after bus registration, so partial registration failures need correct unwind at the bus layer.

## Test/Build Signals
Successful registration creates driver sysfs nodes and emits add uevents. Duplicate registration yields `-EBUSY`, uninitialized buses produce explicit error logs, and overly long override strings are rejected. Functional tests usually involve registering/unregistering a driver, enumerating bound devices, and observing driver sysfs files.
