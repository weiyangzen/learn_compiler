# Research: sources/linux/include/linux/siox.h

## Purpose
`siox.h` defines the SIOX device and driver interface. It describes devices managed by a SIOX master, driver callbacks for data exchange and lifecycle events, registration helpers, and conversion helpers for the Linux driver model.

## Important APIs/data structures
- `struct siox_device` embeds a `struct device`, links into a master device list, stores type and input/output byte counts, status fields, connection state, statistics, and sysfs/kernfs nodes for status/watchdog attributes.
- `struct siox_driver` provides `probe`, `remove`, `shutdown`, `set_data`, and `get_data` callbacks plus an embedded `struct device_driver`.
- `to_siox_device()` and `to_siox_driver()` convert generic driver-model objects to SIOX-specific containers.
- Registration helpers include `__siox_driver_register()`, `siox_driver_register()`, `siox_driver_unregister()`, and `module_siox_driver()`.
- State helpers include `siox_device_synced()` and `siox_device_connected()`.

## Control flow
A SIOX driver registers with `siox_driver_register()`. The driver core binds matching `siox_device` instances and calls `probe()`. During SIOX cycles, framework code invokes `set_data()` to deliver input/status bytes and `get_data()` to collect output bytes, with the framework owning the status byte. Removal and shutdown callbacks handle teardown.

## Dependencies
The header includes `linux/device.h` and relies on list, module, kernfs, and integer type definitions from kernel headers included by device contexts.

## Integration points
It integrates SIOX devices with the Linux driver model and module-driver boilerplate. Kernfs node pointers indicate sysfs exposure for connection and error/watchdog state.

## Risks
The comments specify that `set_data()` and `get_data()` buffers exclude the status byte, which is handled by the framework; drivers that include it themselves will misalign data. `to_siox_driver()` accepts NULL and returns NULL, so callers must handle that. Statistics and connection state are framework-owned and should not be updated arbitrarily by drivers.

## Test/build signals
Build signals include SIOX master and client drivers. Runtime validation should cover driver registration and binding, data-cycle callback buffer sizes, connection/sync state reporting, watchdog and status error counters, sysfs/kernfs attribute behavior, and module unregister cleanup.
