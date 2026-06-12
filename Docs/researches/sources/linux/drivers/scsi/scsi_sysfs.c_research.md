# Research: sources/linux/drivers/scsi/scsi_sysfs.c

## Purpose

`scsi_sysfs.c` implements the SCSI bus and device sysfs model. It registers the `scsi` bus and `scsi_device` class, defines host and device attributes, wires driver probe/remove/shutdown callbacks, publishes scanned devices and targets, and removes devices and targets safely.

## Important APIs/data structures

- State name helpers: `scsi_device_state_name()` and `scsi_host_state_name()`.
- `scsi_bus_type`: bus with match, uevent, probe, remove, shutdown, and PM operations.
- Host attributes: scan, state, supported/active mode, host reset, EH deadline, queue and protection capabilities, and host busy counters.
- Device attributes: type, scsi_level, vendor/model/rev, rescan, delete, state, timeout, queue depth/type, VPD/inquiry binary attributes, event toggles, blacklist flags, WWID/serial, device handler state, and CDL controls.
- Public lifecycle APIs: `scsi_sysfs_register()`, `scsi_sysfs_unregister()`, `scsi_sysfs_add_host()`, `scsi_sysfs_device_initialize()`, `scsi_sysfs_add_sdev()`, `__scsi_remove_device()`, `scsi_remove_device()`, `scsi_remove_target()`, `__scsi_register_driver()`, and `scsi_register_interface()`.

## Control flow

Registration creates the SCSI bus and `scsi_device` class. Device allocation calls `scsi_sysfs_device_initialize()`, which initializes the generic device and class device, names them by host/channel/id/lun, attaches transport setup, adds the device to host and target lists under the host lock, and holds the target reap reference. `scsi_sysfs_add_sdev()` first ensures the target is visible, enables runtime PM, attaches device handlers, adds the generic device and class device, adds transport data, marks the device visible, and optionally registers a bsg queue.

Removal begins through sysfs `delete`, `scsi_remove_device()`, `__scsi_remove_device()`, or target removal. Visible devices transition through cancel/delete states, unregister bsg and class devices, remove transport/sysfs visibility, destroy block queues, drop tag references, call low-level destroy hooks, destroy transport state, reap the target, and finally release the device. Target removal iterates matching devices under the host lock and removes them one by one.

## Dependencies

This file depends on Linux device model, class and bus APIs, sysfs attributes, runtime PM, bsg, block queues, RCU for VPD page pointers, SCSI transport, device handler, driver, devinfo, and logging interfaces. It integrates with `scsi_pm.c` through `scsi_bus_pm_ops` when PM is enabled.

## Integration points

`scsi_scan.c` initializes and publishes devices through this file, and uses `__scsi_remove_device()` for scan failure unwind. `scsi_proc.c` calls `scsi_remove_device()` for legacy manual removal. `scsi_priv.h` exports `scsi_bus_type`, `scsi_shost_groups`, and sysfs lifecycle declarations. Low-level SCSI drivers register through `__scsi_register_driver()` and bind via the bus match/probe path.

## Risks

Device and target teardown is race-sensitive. The delete sysfs handler must break active protection before removing its own attribute, concurrent delete calls rely on serialized state transitions, and release paths free VPD data with RCU. Attribute stores can mutate queue timeouts, queue depth, device state, and EH deadlines, so validation and locking are important. `scsi_sysfs_add_sdev()` can partially publish a device and must unwind correctly on class-device add failures.

## Test/build signals

Build should cover PM, bsg, SCSI device handler, and default configurations. Runtime validation includes correct `/sys/bus/scsi` registration, expected host and device attributes, working manual scan/rescan/delete attributes, correct driver modalias events, successful device removal without leaked targets, and stable behavior under repeated sysfs state changes.
