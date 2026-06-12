# Research: sources/linux/include/linux/configfs.h

## Purpose
Defines the kernel-facing configfs object model, allowing subsystems to expose user-created configuration objects as filesystem directories and files.

## Important APIs/Data Structures
Core structures are `struct config_item`, `struct config_group`, `struct config_item_type`, `struct configfs_attribute`, `struct configfs_bin_attribute`, `struct configfs_item_operations`, `struct configfs_group_operations`, and `struct configfs_subsystem`. Helpers include item/group initialization, reference get/put, group lookup, default group addition/removal, subsystem/group registration, and dependency management. Attribute macros include `CONFIGFS_ATTR*` and `CONFIGFS_BIN_ATTR*`.

## Control Flow
Subsystems register a root `configfs_subsystem`. User mkdir/write/link operations call group and item callbacks such as `make_item`, `make_group`, `drop_item`, `allow_link`, and attribute show/store functions. Reference counts and destructors control item lifetime after filesystem removal.

## Dependencies
The header depends on stat modes, types, list heads, krefs, mutexes, modules, dentries, and container macros. Correct use also depends on the configfs documentation referenced in the file header.

## Integration Points
Configfs subsystems define item types and callbacks, then register with the configfs core. Attribute arrays and binary attributes become files under each item. Dependency APIs coordinate references between configfs objects, with locked and unlocked variants depending on callback context.

## Risks
Lifetime and reference-counting bugs are the main risk. The header warns that dependency helpers have strict sleep/context rules and must not be called from the wrong callback phase. Incorrect attribute visibility or default-group handling can expose inconsistent filesystem state.

## Test/Build Signals
Build a subsystem using text and binary attributes, default groups, dynamic groups, and symlink callbacks. Runtime tests should exercise mkdir/rmdir, read/write, link/drop-link, subsystem unregister, and dependency behavior under concurrent userspace access.
