# Research: sources/linux/include/linux/sysfs.h

## Purpose
Defines the kernel-facing sysfs attribute, binary attribute, group, and helper API used to expose kobject state through the sysfs virtual filesystem. It also provides no-op compatibility stubs when `CONFIG_SYSFS` is disabled.

## Important APIs/Data Structures
`struct attribute`, `struct attribute_group`, `struct bin_attribute`, and `struct sysfs_ops` are the core declarations. Attribute helper macros such as `__ATTR`, `__ATTR_RO`, `ATTRIBUTE_GROUPS`, `BIN_ATTR_*`, and `SYSFS_GROUP_VISIBLE()` create static sysfs descriptions. Runtime APIs include directory, file, group, link, ownership, notification, namespace, and formatted-output helpers such as `sysfs_create_file_ns()`, `sysfs_create_group()`, `sysfs_notify()`, `sysfs_emit()`, and `sysfs_get_dirent()`.

## Control Flow
Callers declare attributes or groups, register them against a `struct kobject`, and remove them on teardown. Visibility callbacks are invoked while creating or updating groups. Wrapper helpers default namespace arguments to `NULL`; `CONFIG_SYSFS=n` turns most operations into success-returning stubs.

## Dependencies
The header depends on kernfs, kobject namespace types, lockdep, stat modes, atomics, and basic list/compiler helpers. It wraps kernfs functions for namespace enabling, lookup, refcounting, and notification.

## Integration Points
Device, bus, class, module, and subsystem code include this header indirectly to publish sysfs ABI files. Binary attributes integrate with file, mmap, address-space, read/write, and seek callbacks.

## Risks
Permission macros intentionally reject unsafe or malformed modes at build time. Dynamic attributes need `sysfs_attr_init()` for lockdep. Visibility callbacks must not return unsupported permission bits. `CONFIG_SYSFS` stubs can hide missing runtime coverage.

## Test/Build Signals
Compile coverage should include `CONFIG_SYSFS`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_CFI` permutations. Sysfs ABI tests should check permissions, group visibility, removal during active access, binary reads, namespace behavior, and fallback builds.
