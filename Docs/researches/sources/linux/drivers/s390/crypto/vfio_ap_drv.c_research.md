# Research: sources/linux/drivers/s390/crypto/vfio_ap_drv.c

## Purpose

This file is the VFIO AP module entry point. It creates the matrix root device, registers the AP queue driver for supported CEX queue types, initializes the s390 debug feature area, and registers mediated-device support used to pass AP queues through to KVM guests.

## Important APIs/Data Structures

The file defines the global `struct ap_matrix_dev *matrix_dev` and `debug_info_t *vfio_ap_dbf_info`. `matrix_dev` contains the matrix device, host AP configuration info, mdev list and locks, VFIO AP driver pointer, and mdev parent/type data declared in `vfio_ap_private.h`.

The `vfio_ap_drv` `struct ap_driver` provides callbacks for queue probe/remove, resource-in-use checks, host AP configuration changes, and scan completion. The matrix device exposes a read-only `features` sysfs attribute reporting `guest_matrix hotplug ap_config`.

## Control Flow

Module initialization first registers the debug area, verifies AP instructions are available, creates the matrix device hierarchy, registers the AP queue driver, and finally registers mdev support. Matrix-device creation registers a root device, a private `matrix` bus, allocates `matrix_dev`, optionally fills AP configuration via `ap_qci()`, initializes locks and lists, registers the matrix device, and registers the matrix driver.

Module exit reverses the operational registrations: mdev unregister, AP driver unregister, matrix device destroy, and debug unregister.

## Dependencies

This file depends on AP bus helpers and device IDs from the AP subsystem, facility test support for PQAP(QCI), VFIO AP private interfaces from `vfio_ap_private.h`, and debug wrappers from `vfio_ap_debug.h`. It delegates most mediated-device and queue behavior to `vfio_ap_ops.c`.

## Integration Points

The AP bus calls `vfio_ap_mdev_probe_queue()` and `vfio_ap_mdev_remove_queue()` for matching CEX4 through CEX8 queue devices. The mdev layer is registered through `vfio_ap_mdev_register()`. AP bus configuration notifications are forwarded to VFIO AP through `vfio_ap_on_cfg_changed()` and `vfio_ap_on_scan_complete()`.

## Risks

Initialization has multiple dependent registrations, so unwind order matters. One notable path is an early `-ENODEV` after debug initialization when AP instructions are unavailable; that path returns without unregistering the debug area in this file. Matrix-device setup also depends on correct root-device handling and preserving `matrix_dev` lifetime through device release.

## Test/Build Signals

Build requires VFIO, mdev, AP bus, and s390 facility/debug support. Runtime signals include the `vfio_ap` root and `matrix` device appearing, the `features` sysfs attribute returning the expected feature names, AP queue devices binding only for CEX4 or later queue types, successful mdev parent registration, and clean unload without leaked matrix or debug resources.
