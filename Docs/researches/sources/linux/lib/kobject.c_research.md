# Research: sources/linux/lib/kobject.c

## Purpose
This file implements the core kobject and kset lifecycle library: naming, initialization, sysfs directory creation, reference counting, moves/renames, dynamic object creation, kset registration, and namespace operations.

## Important APIs and Data Structures
- Kobject APIs include `kobject_init()`, `kobject_add()`, `kobject_init_and_add()`, `kobject_del()`, `kobject_get()`, `kobject_get_unless_zero()`, `kobject_put()`, `kobject_rename()`, `kobject_move()`, `kobject_get_path()`, and `kobject_create_and_add()`.
- Kset APIs include `kset_init()`, `kset_register()`, `kset_unregister()`, `kset_find_obj()`, and `kset_create_and_add()`.
- Sysfs integration uses `struct kobj_type`, `struct attribute`, `struct sysfs_ops`, `default_groups`, and `kernfs_node`.
- Namespace operations use `struct kobj_ns_type_operations` and `kobj_ns_ops_tbl`.

## Control Flow
Initialization sets kref, list entry, and state flags, then assigns the ktype. Add paths format the name, choose a parent directly or through the kset, join the kset list, create the sysfs directory and default groups, hold an extra sysfs reference, and mark the object as in sysfs. Delete removes default groups, sends an automatic remove uevent if needed, removes sysfs state, leaves the kset, and drops parent state. Final `kobject_put()` runs cleanup through the kref release path, optionally delayed under debug config, calls the ktype release method, frees the name, and drops the parent reference.

## Dependencies
The file depends on kobject declarations, string/slab/random helpers, sysfs/kernfs APIs, krefs, spinlocks, and the uevent API. Namespace logic integrates with kernel namespace abstractions through `struct ns_common`.

## Integration Points
Sysfs-facing subsystems embed kobjects and provide ktypes with release, sysfs ops, default attributes, ownership, and namespace callbacks. `kobject_uevent_env()` from `kobject_uevent.c` is called for move and cleanup events. Ksets group related kobjects, provide uevent operations, and expose lists for lookup.

## Risks
The lifecycle rules are strict: after init/add, callers must use `kobject_put()` rather than freeing memory directly. Missing `ktype->release` is logged as a broken object pattern. Names containing `/` are rewritten to `!`, which can surprise callers. Rename and move require caller-side exclusion against concurrent operations and name conflicts. Sysfs and kset cleanup must remain balanced to avoid leaked references or dangling parent pointers.

## Test/Build Signals
Runtime signals include WARNs for uninitialized get/put/add, duplicate sysfs names, missing release methods, and optional delayed release under `CONFIG_DEBUG_KOBJECT_RELEASE`. Build coverage is broad through sysfs and driver core users; there are no local unit tests in this file.
