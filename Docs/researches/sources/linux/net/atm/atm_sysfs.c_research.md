# Research: sources/linux/net/atm/atm_sysfs.c

## Purpose
`atm_sysfs.c` provides the ATM device class and sysfs attributes for registered ATM devices.

## Important APIs and Data Structures
The file defines read-only device attributes: `address`, `atmaddress`, `atmindex`, `carrier`, `type`, and `link_rate`. `atm_class` is the sysfs class named `atm`, with custom release and uevent callbacks.

Public APIs are `atm_register_sysfs()`, `atm_unregister_sysfs()`, `atm_sysfs_init()`, and `atm_sysfs_exit()`.

## Control Flow
`atm_sysfs_init()` registers the class. `atm_register_sysfs()` initializes the embedded device in `struct atm_dev`, sets class/parent/name, calls `device_register()`, then creates each attribute file. If an attribute creation fails, it removes already-created files and deletes the device. `atm_unregister_sysfs()` deletes the device, and `atm_release()` frees the containing `atm_dev`.

Attribute show functions format device type, ESI address, local ATM addresses, ATM index, carrier state, and link rate. `atm_uevent()` adds a `NAME=typeN` environment variable.

## Dependencies
The file depends on the driver core, kobject uevent support, ATM device structures, class registration, and ATM resource/common headers.

## Integration Points
ATM device registration paths call `atm_register_sysfs()` so devices appear under the ATM class. Address display reads the same `adev->local` list managed by `addr.c`. Link/carrier values expose ATM physical device state to userspace.

## Risks
The error path calls `device_del()` after `device_register()` but does not remove files beyond those already created; this is correct for partial creation but relies on driver-core lifecycle expectations. `atmaddress_show()` formats into one page while iterating all local addresses, so output can truncate if many addresses exist.

## Test and Build Signals
Build signals require `CONFIG_ATM`. Runtime tests should cover class registration, device add/remove, all sysfs files, uevent content, link rate formatting for known constants and fallback rates, and cleanup on attribute creation failure.
