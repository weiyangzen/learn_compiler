# Research: sources/linux/drivers/firmware/arm_scmi/bus.c

## Purpose

This file implements the SCMI protocol bus. It lets SCMI client drivers request protocol/name devices, matches SCMI devices to drivers, manages SCMI device lifetime, exposes modalias/sysfs attributes, forwards PM callbacks, and registers/unregisters the bus.

## Important APIs/Data Structures

- `scmi_bus_type` defines the `scmi_protocol` bus with match, probe, remove, uevent, dev groups, and PM ops.
- `scmi_requested_devices` is an IDR keyed by protocol ID that stores requested SCMI device names.
- `struct scmi_requested_dev` records a client driver's `scmi_device_id` request.
- `scmi_requested_devices_nh` is an exported blocking notifier chain for request/unrequest events.
- `scmi_device_create()` and `scmi_device_destroy()` are exported for SCMI core device creation and removal.
- `scmi_driver_register()` and `scmi_driver_unregister()` bridge SCMI drivers into the Linux driver core.

## Control Flow

- SCMI driver registration first registers each ID-table entry as a requested device, then fills the embedded `device_driver` and calls `driver_register()`.
- Requested device registration rejects duplicates per protocol/name and rejects normal clients when raw mode is active without coexistence.
- `scmi_device_create()` creates either one named SCMI device or all requested devices for a protocol under a parent SCMI instance.
- `__scmi_device_create()` avoids duplicate child devices, enforces uniqueness of the SystemPower protocol device, allocates an ID, names the device `scmi_dev.N`, and registers it.
- Matching compares protocol ID and name from the driver's ID table while skipping internal transport devices.
- Bus init registers `scmi_protocol` at `subsys_initcall`; exit destroys remaining devices, unregisters the bus, and destroys the IDA.

## Dependencies

- Depends on SCMI public and internal types from `common.h`.
- Depends on Linux driver core, device tree fwnodes, IDA/IDR, mutexes, atomic variables, blocking notifier chains, and module APIs.
- Raw-mode behavior depends on `CONFIG_ARM_SCMI_RAW_MODE_SUPPORT` and `CONFIG_ARM_SCMI_RAW_MODE_SUPPORT_COEX`.

## Integration Points

- The main SCMI driver calls `scmi_device_create()` as protocols are discovered for each SCMI server instance.
- SCMI client protocol drivers call `scmi_driver_register()` and trigger device requests for their supported protocol/name pairs.
- The notifier chain informs the SCMI core when late-loaded drivers request or unrequest devices.
- Sysfs exposes `protocol_id`, `name`, and `modalias`, supporting inspection and module autoloading.

## Risks

- Device request/unrequest manipulates global IDR state and calls notifiers outside/around mutex regions; ordering must avoid duplicate devices and deadlocks.
- `scmi_child_dev_find()` drops the reference returned by `device_find_child()` before returning the typed pointer, so users must not assume they own a ref.
- SystemPower uniqueness is enforced globally by an atomic flag; failed or unusual teardown paths must reset it through device destruction.
- Raw mode intentionally blocks normal client registration unless coexistence is enabled.

## Test/Build Signals

- Build signal: exports for SCMI client drivers and the SCMI core must resolve.
- Runtime signal: `SCMI protocol bus registered` appears and devices expose expected sysfs attributes.
- Driver binding signal: client probe is deferred with `-EPROBE_DEFER` until `scmi_dev->handle` is populated.
- Regression signals include duplicate request errors, SystemPower uniqueness warnings, or missing notifier events for late client drivers.
