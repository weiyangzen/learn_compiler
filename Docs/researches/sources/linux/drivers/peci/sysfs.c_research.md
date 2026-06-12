# Research: sources/linux/drivers/peci/sysfs.c

## Purpose
This file defines the PECI bus and device sysfs controls. It provides a bus-level `rescan` attribute to discover devices on all registered PECI controllers and a device-level `remove` attribute to unregister individual PECI devices.

## Important APIs/Data Structures
- `BUS_ATTR_WO(rescan)` exposes a write-only bus attribute.
- `DEVICE_ATTR_IGNORE_LOCKDEP(remove, 0200, NULL, remove_store)` exposes per-device removal.
- `peci_bus_groups[]` and `peci_device_groups[]` are consumed by the bus and device types.
- `rescan_controller()` calls `peci_controller_scan_devices()` for controller devices.
- `remove_store()` calls `peci_device_destroy()` after `device_remove_file_self()`.

## Control Flow
Writing a boolean true value to the bus `rescan` file iterates over devices on `peci_bus_type`, filters for controller device type, and scans each controller's address range. Writing true to a PECI device `remove` file removes the sysfs file itself and then destroys the device.

## Dependencies
The file depends on the PECI bus/controller/device types from `core.c` and `device.c`, boolean parsing through `kstrtobool()`, and the Linux driver model sysfs attribute group APIs.

## Integration Points
`peci_bus_groups` is assigned to `peci_bus_type.bus_groups` in `core.c`. `peci_device_groups` is assigned to `peci_device_type.groups` in `device.c`. Device removal shares the same `peci_device_destroy()` path used during controller teardown.

## Risks
Rescan returns the first non-zero error from any controller scan, but normal missing devices are suppressed in `peci_device_create()`. Device removal must coordinate with controller removal, handled by the deletion lock in `device.c`. Boolean false writes are treated as no-ops that still consume the input.

## Test/Build Signals
Build signals include correct external declarations in `internal.h`. Runtime signals include `/sys/bus/peci/rescan`, per-device `remove` files, successful rediscovery after a true rescan write, and no double-unregister warnings when device and controller removal race.
