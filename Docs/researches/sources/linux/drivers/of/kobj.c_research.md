# Research: sources/linux/drivers/of/kobj.c

## Purpose
`kobj.c` exposes live Device Tree nodes and properties through sysfs under `/sys/firmware/devicetree`. It defines node kobject behavior and helper functions used by core and dynamic-tree code to attach, detach, add, remove, and update property bin attributes.

## Important APIs/Data Structures
- `of_node_ktype` supplies the kobject release function for device nodes.
- `of_node_is_attached()` reports whether a node is present in sysfs.
- `__of_add_property_sysfs()`, `__of_remove_property_sysfs()`, `__of_update_property_sysfs()` manage property bin attributes.
- `__of_attach_node_sysfs()` and `__of_detach_node_sysfs()` manage node kobjects and their property files.
- Internal helpers: `of_node_is_initialized()`, `of_node_property_read()`, and `safe_name()`.

## Control Flow
Attaching a node assigns it to `of_kset`, chooses a sysfs name, adds the kobject under the parent node or as `base`, creates bin attributes for all properties, and takes an extra node reference for the sysfs attachment. Detaching removes all property bin files, deletes the kobject, and drops the sysfs-held reference. Adding a property initializes a bin attribute, uses `safe_name()` to avoid duplicate sysfs filenames, hides values for `security-*` properties by setting size zero and mode `0400`, and creates the bin file. Updating removes the old bin file first, then adds the replacement.

## Dependencies
This file depends on kobjects, sysfs/kernfs, property storage from OF core, allocation helpers, and private globals `of_kset` and the dynamic release hook. It compiles no-op behavior for release when `CONFIG_OF_DYNAMIC` is absent and no-op sysfs helpers through `of_private.h` when OF kobjects are disabled.

## Integration Points
`base.c` calls attach helpers during `of_core_init()` and property mutation helpers during add/remove/update. `dynamic.c` calls attach/detach helpers when nodes are added or removed at runtime. Userspace and tooling consume the resulting sysfs ABI.

## Risks
Sysfs names may collide with real property names; `safe_name()` retries with `#N` suffixes only up to 16 attempts. Property attr names are dynamically allocated and must be freed on removal. Secure property handling prevents value reads by reporting a zero-sized file, but the property remains represented. `__of_detach_node_sysfs()` uses `BUG_ON()` if the node was never initialized, so callers must only detach initialized nodes.

## Test/Build Signals
Build coverage depends on `CONFIG_OF_KOBJ` and `CONFIG_SYSFS`. Runtime signals include warnings on duplicate names and attribute creation failures. Userspace-visible validation is the presence and readability of `/sys/firmware/devicetree/base` and property files.
