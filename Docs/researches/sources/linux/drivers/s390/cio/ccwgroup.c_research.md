# Research: sources/linux/drivers/s390/cio/ccwgroup.c

## Purpose
`ccwgroup.c` implements the ccwgroup bus, which groups multiple ccw devices into one logical device for drivers that require several subchannels. It provides group creation, online/offline sysfs control, ungrouping, symlink management, bus/driver registration helpers, and slave-device probe/remove helpers.

## Important APIs/Data Structures
Important public APIs include `ccwgroup_create_dev()`, `ccwgroup_set_online()`, `ccwgroup_set_offline()`, `dev_is_ccwgroup()`, `ccwgroup_driver_register()`, `ccwgroup_driver_unregister()`, `ccwgroup_probe_ccwdev()`, and `ccwgroup_remove_ccwdev()`. The bus is `ccwgroup_bus_type`. Each group device tracks member ccw devices, count, online/offline state, an atomic online/offline guard, a registration mutex, and delayed ungroup work through `struct ccwgroup_device`.

## Control Flow
Module init registers the ccwgroup bus and a bus notifier. Group creation parses comma-separated bus IDs, gets each ccw device, verifies all devices are present, bound to the same ccw driver, have matching `driver_info`, and are not already grouped, then stores the group pointer in each member's driver data. It initializes the group device, optionally calls the ccwgroup driver's setup hook, registers the device, and creates sysfs links from group to members and members back to the group.

Sysfs `online` calls driver set-online or set-offline under a device lock and atomic guard. Sysfs `ungroup` only succeeds offline, removes itself, and unregisters the group. Bus unbind notifications schedule ungroup work. Member ccw removal forces the member offline and unregisters the whole group.

## Dependencies
The file depends on Linux bus/device/sysfs APIs, ccw device lookup by ID, `struct ccwgroup_device` and `struct ccwgroup_driver` from s390 ccwgroup headers, spinlocks on ccw devices, workqueues, and module infrastructure.

## Integration Points
Network and other multi-subchannel s390 drivers register ccwgroup drivers and create group devices through this API. Slave ccw drivers can use the dummy probe and group-aware remove helper. Sysfs exposes `online`, `ungroup`, `cdevN`, and `group_device` relationships.

## Risks
Group creation stores group pointers in member ccw driver data before final registration; all error paths must release devices and clear those pointers through the device release path. Online/offline and ungrouping race protection depends on the atomic `onoff` field plus the registration mutex. Symlink creation is two-phase and must unwind both directions on failure. Removing one member invalidates the whole logical group.

## Test/Build Signals
Build coverage requires `CONFIG_CCWGROUP`. Runtime signals include `ccwgroup` bus registration, successful creation from valid bus ID lists, rejection of mismatched or already-grouped devices, working `online` sysfs transitions, ungroup only while offline, correct symlink creation/removal, and automatic ungroup when a driver unbinds or a member ccw device disappears.
