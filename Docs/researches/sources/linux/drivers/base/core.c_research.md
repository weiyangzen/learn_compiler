# Research: sources/linux/drivers/base/core.c

## Purpose
`core.c` is the central implementation of the Linux device model. It owns generic device registration and teardown, device-link and firmware-link dependency tracking, common sysfs attribute plumbing, device hierarchy placement, class symlink handling, root-device helpers, device creation convenience APIs, and generic matching/printing helpers.

## Important APIs and Data Structures
- Device lifecycle entry points: `device_initialize()`, `device_add()`, `device_register()`, `device_del()`, `device_unregister()`, `get_device()`, `put_device()`, `kill_device()`.
- Device-link machinery: `struct device_link`, `device_link_add()`, `device_link_del()`, `device_link_remove()`, `device_link_wait_removal()`, link-status sysfs attributes, `device_links_read_lock()`, and the internal link ordering/status helpers.
- Firmware-link machinery: `fwnode_link_add()`, `fwnode_links_purge()`, `fw_devlink_purge_absent_suppliers()`, and a large set of internal helpers that turn firmware-described supplier/consumer relationships into runtime device links.
- Sysfs/device helpers: `device_add_groups()`, `device_remove_groups()`, `devm_device_add_group()`, `device_create_file()`, `device_remove_file()`, `device_create_bin_file()`, `device_remove_bin_file()`.
- Naming and placement helpers: `dev_set_name()`, `get_device_parent()`, glue-directory support, `device_create_sys_dev_entry()`, `devices_kset_move_*()`.
- Convenience registration APIs: `__root_device_register()`, `root_device_unregister()`, `device_create()`, `device_create_with_groups()`, `device_destroy()`, `device_rename()`, `device_move()`.
- Fwnode attachment helpers: `set_primary_fwnode()`, `set_secondary_fwnode()`, `device_remove_of_node()`, `device_add_of_node()`, `device_set_of_node_from_dev()`, `device_set_node()`, `get_dev_from_fwnode()`.
- Matching helpers: `device_match_name()`, `device_match_type()`, `device_match_of_node()`, `device_match_fwnode()`, `device_match_devt()`, `device_match_acpi_dev()`, `device_match_acpi_handle()`, `device_match_any()`.

## Control Flow
- `device_initialize()` prepares a `struct device` for the rest of the driver core: initialize the device kobject, mutexes, devres lists, PM state, software-node linkage, and the consumer/supplier link lists.
- `device_add()` is the core registration pipeline. After ensuring a private `device_private` exists and a stable name is available, it resolves the parent kobject, registers the device kobject, notifies platform hooks, creates standard sysfs attributes, sets up class symlinks, installs bus-specific state through `bus_add_device()`, publishes PM sysfs, creates `/sys/dev` entries for `devt`, emits `BUS_NOTIFY_ADD_DEVICE` and `KOBJ_ADD`, links the device into fw_devlink processing, marks it ready to probe, runs `bus_probe_device()`, then finally inserts it into the parent's child list and the class device list.
- `device_del()` is the reverse pipeline. It marks the device dead under the device lock, clears `fwnode->dev` ownership, emits `BUS_NOTIFY_DEL_DEVICE`, removes PM/class/bus/sysfs state, purges deferred probe and device links, releases devres, emits `BUS_NOTIFY_REMOVED_DEVICE` and `KOBJ_REMOVE`, deletes the kobject, and finally cleans up glue directories.
- Device links have their own lifecycle layered on top of normal device registration. `device_link_add()` validates flags, enforces graph constraints such as no reverse dependency cycles for normal links, may pre-activate runtime PM on suppliers, allocates/publishes a `struct device_link`, reorders PM/device lists so consumers stay after suppliers, and integrates the link into sysfs through the `devlink` class.
- Link teardown is split between logical removal (`device_link_del()` / `device_link_remove()`) and eventual object destruction. Actual free is deferred through a dedicated workqueue so removal can wait for SRCU readers, PM runtime references, and sysfs release ordering.
- Firmware-link handling starts earlier than device object creation. `fwnode_link_add()` records consumer/supplier relationships between `struct fwnode_handle` objects, and later fw_devlink logic converts those into runtime `device_link`s as concrete devices appear. Missing or non-device firmware nodes are handled by purging or reparenting dangling consumers.
- Attribute-group support is generic and layered. `device_add_attrs()` merges class groups, type groups, per-device groups, optional `online`/`removable`/`waiting_for_supplier` files, and physical-location metadata with explicit rollback on failure.
- Class and glue-directory handling in `get_device_parent()`, `device_add_class_symlinks()`, and `cleanup_glue_dir()` solve a subtle namespace problem: class devices may need synthetic intermediate directories so multiple child devices under the same physical parent do not collide in sysfs.

## Dependencies
- This file is the convergence point for much of the driver core: it depends on the bus layer (`bus_add_device()`, `bus_probe_device()`, `bus_remove_device()`), class layer, PM core, sysfs/kobject code, firmware node infrastructure, OF/ACPI helpers, notifier chains, devtmpfs, and devres.
- Link management uses SRCU, a dedicated workqueue, runtime PM helpers, and ordering hooks for the PM core and `devices_kset`.
- Fwnode processing depends on common firmware-node list structures and on OF/ACPI-backed device relationships established outside this file.

## Integration Points
- Nearly every other device-model file integrates here because normal device lifetime flows through `device_add()` and `device_del()`.
- `bus.c` plugs into the generic pipeline for bus-specific publication and probing; `class.c` plugs in for class symlinks and class-device membership.
- Userspace sees the output of this file directly in `/sys/devices`, `/sys/dev`, device attributes like `uevent`, `online`, `removable`, and the `devlink` class hierarchy for supplier/consumer links.
- Runtime PM, deferred probing, fw_devlink, and devtmpfs all rely on the ordering and event timing in this file. Small changes to callback order can create system-wide regressions.
- Convenience APIs such as `device_create()` and `__root_device_register()` make this file the common entry point for large classes of simple devices that do not open-code kobject setup.

## Risks
- The file combines many subsystems with strict ordering rules. `device_add()` and `device_del()` have long rollback/teardown chains; an error in the order of sysfs removal, klist updates, PM state changes, or link purges can cause leaks, stale links, or use-after-free races.
- fw_devlink and device-link graph management are especially sensitive to partial registration states. The code explicitly handles suppliers that are not fully registered yet, devices that have not probed, and non-device firmware nodes; simplifying those cases incorrectly would create deadlocks or broken probe ordering.
- Glue-directory cleanup documents a real race between removing an empty synthetic directory and concurrently adding a new child. The locking and refcount checks there are subtle and easy to regress.
- Device link teardown is asynchronous. Callers that assume immediate destruction without using the provided synchronization hooks can observe stale link objects.
- This file is large and highly exported. Behavioral regressions can compile cleanly yet break broad swaths of driver code at runtime.

## Test and Build Signals
- Build signals include many initcalls and exported symbols. `postcore_initcall(devlink_class_init)` and `late_initcall(sync_state_resume_initcall)` indicate that pieces of this file participate in staged boot initialization.
- Runtime signals are concrete: successful device registration creates the expected `/sys/devices` node, optional `/sys/dev/<major>:<minor>` link, class/bus symlinks, and PM attributes; device-link registration creates `devlink` class devices and supplier/consumer symlinks.
- Practical validation should cover error rollback in `device_add()`, repeated add/remove cycles for dynamically allocated devices, fw_devlink dependency ordering, runtime PM link behavior, and correct cleanup after `device_unregister()`.
- There are no file-local unit tests in the source. Diagnostics come from sysfs state, device/bus notifications, PM ordering behavior, deferred-probe interactions, and warnings emitted by the explicit validation paths in link and attribute setup.
