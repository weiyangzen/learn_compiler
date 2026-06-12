# Research: sources/linux/drivers/vfio/mdev/mdev_core.c

## Purpose
This file implements mediated device parent registration, mdev instance creation/removal, global mdev tracking, and mdev bus/class initialization.

## Important APIs and Data Structures
Important state includes the global `mdev_list`, `mdev_list_lock`, and `mdev_bus_compat_class`. Exported APIs are `mdev_register_parent()`, `mdev_unregister_parent()`, `mdev_device_create()`, and `mdev_device_remove()`.

## Control Flow
Parent registration initializes parent state, creates supported-type sysfs files, adds a compatibility class link, and emits a uevent. Sysfs `create` calls `mdev_device_create()`, which checks duplicate UUIDs and available instances, initializes the child device on the mdev bus, attaches the target mdev driver, creates per-device sysfs links, and marks it active. Removal reverses sysfs and device registration while respecting parent unregister locking.

## Dependencies
Dependencies include the Linux device model, sysfs helpers from `mdev_sysfs.c`, `mdev_bus_type` from `mdev_driver.c`, GUID handling, class compatibility links, and `linux/mdev.h`.

## Integration Points
Provider drivers call parent register/unregister; mdev users create devices through sysfs type directories. The mdev bus driver attach path is explicitly invoked through `device_driver_attach()`.

## Risks
UUID uniqueness and instance accounting are protected by the global list lock. Parent unregistration races are controlled with `unreg_sem`; creation/removal uses trylock and can fail with `-ENODEV`. Device release must rebalance type kobject and available-instance references.

## Test and Build Signals
Signals include mdev bus registration, parent sysfs creation, create/remove sysfs operations, duplicate UUID rejection, available instance exhaustion, parent unregister removing children, and module exit unregistering the bus.
