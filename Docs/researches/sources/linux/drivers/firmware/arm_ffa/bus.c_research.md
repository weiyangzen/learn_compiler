# Research: sources/linux/drivers/firmware/arm_ffa/bus.c

## Purpose

This file implements the Arm FF-A Linux bus. It provides FF-A device and driver registration, UUID-based matching, sysfs attributes, uevents, device lifetime management, and bus initialization.

## Important APIs/Data Structures

- `ffa_bus_type` defines the `arm_ffa` bus with match, probe, remove, uevent, and device attribute groups.
- `ffa_driver_register()` and `ffa_driver_unregister()` export FF-A driver registration.
- `ffa_device_register()` and `ffa_device_unregister()` create and remove `struct ffa_device` instances from discovered FF-A partitions.
- `ffa_device_is_valid()` walks the bus to validate a device pointer.
- Sysfs attributes expose `partition_id`, `uuid`, and `modalias`; uevents use `arm_ffa:%04x:%pUb`.
- `ffa_bus_id` allocates stable per-device numeric IDs.

## Control Flow

- `arm_ffa_bus_init()` registers the bus at `subsys_initcall` time.
- Driver registration validates that a probe callback and ID table exist, fills the embedded `device_driver`, and calls `driver_register()`.
- Device registration allocates an ID and `struct ffa_device`, initializes bus, release, DMA mask, VM ID, properties, ops, and UUID, then calls `device_register()`.
- Matching scans the driver ID table for a UUID match; FF-A v1.0 devices with a null UUID match provisionally so a bus notifier can resolve UUID during binding.
- Probing rejects devices whose UUID is still null and otherwise calls the FF-A driver's probe callback.
- Bus exit unregisters all devices, unregisters the bus, and destroys the ID allocator.

## Dependencies

- Depends on `<linux/arm_ffa.h>` for FF-A device, driver, ID, partition info, and ops types.
- Depends on Linux driver core bus, device, sysfs, uevent, module, IDA, and memory allocation APIs.
- Depends on `common.h` for `ffa_device_match_uuid()` declarations used by the broader FF-A stack.

## Integration Points

- The FF-A interface driver discovers partitions and calls `ffa_device_register()` with the shared FF-A ops table.
- Client FF-A drivers register `struct ffa_driver` instances and match against partition UUIDs.
- Sysfs and modalias support let userspace/module autoloading identify FF-A devices.
- `ffa_devices_unregister()` is exported for the interface driver cleanup path.

## Risks

- `ffa_device_is_valid()` assumes `bus_find_next_device()` returns valid devices until NULL; caller misuse during concurrent unregister could still be delicate.
- FF-A v1.0 null-UUID provisional matching depends on the driver-side bus notifier to fill the UUID before probe.
- Device lifetime depends on `put_device()` after failed registration and `ffa_release_device()` freeing the ID and allocation.
- Matching by UUID only means duplicate or missing UUID data directly affects client binding.

## Test/Build Signals

- Build signal: exports must resolve for FF-A client drivers and the interface driver.
- Runtime signal: `arm_ffa` bus appears with devices named `arm-ffa-N` and sysfs attributes for partition ID, UUID, and modalias.
- Driver binding signal: client probes occur only after UUIDs are non-null.
- Cleanup signal: bus exit unregisters devices without leaked IDA entries.
