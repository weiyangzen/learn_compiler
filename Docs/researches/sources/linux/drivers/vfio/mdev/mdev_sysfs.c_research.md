# Research: sources/linux/drivers/vfio/mdev/mdev_sysfs.c

## Purpose
This file implements the mediated device sysfs ABI for supported types, device creation, metadata reporting, and per-device removal.

## Important APIs and Data Structures
It defines `struct mdev_type_attribute`, type attributes `create`, `device_api`, `name`, `available_instances`, and optional `description`, plus device attribute `remove`. Exported internal helpers include `parent_create_sysfs_files()`, `parent_remove_sysfs_files()`, `mdev_create_sysfs_files()`, and `mdev_remove_sysfs_files()`.

## Control Flow
Parent setup creates `mdev_supported_types`, adds each type kobject, and creates a `devices` directory below each type. Writing a UUID to a type's `create` attribute calls `mdev_device_create()`. Device setup creates symlinks from type to device and device to type. Writing a nonzero value to `remove` removes the device through `device_remove_file_self()` and `mdev_device_remove()`.

## Dependencies
Dependencies include sysfs/kobject/kset APIs, GUID parsing, mdev core create/remove APIs, and mdev driver callbacks such as `get_available()` and `show_description()`.

## Integration Points
`mdev_core.c` uses this file during parent register/unregister and mdev create/remove. Provider drivers supply type names, pretty names, device API strings, and optional descriptions through `struct mdev_type` and `struct mdev_driver`.

## Risks
Sysfs creation has multi-step unwind paths that must remove already-added type kobjects and links. UUID parsing enforces canonical length. Description visibility depends on driver callback presence.

## Test and Build Signals
Signals include correct `mdev_supported_types` layout, UUID create behavior, available instance reporting, optional description visibility, device/type symlinks, and self-removal via the `remove` attribute.
