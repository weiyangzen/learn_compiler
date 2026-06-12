# Research: sources/linux/fs/filesystems.c

## Purpose
This file maintains the global registry of filesystem types known to the kernel. It supports registration, unregistration, lookup with module autoloading, `/proc/filesystems`, the legacy `sysfs(2)` filesystem queries, and early block-device filesystem name listing.

## Important APIs/Data Structures
The central data structure is the linked list headed by `file_systems`, protected by `file_systems_lock`. Important APIs include `register_filesystem()`, `unregister_filesystem()`, `get_filesystem()`, `put_filesystem()`, `get_fs_type()`, `list_bdev_fs_names()`, and the conditional `sysfs` syscall helpers.

## Control Flow
Registration validates optional fs parameter descriptions, rejects names containing dots, rejects already-linked entries, and appends the `struct file_system_type` if no name conflict exists. Unregistration walks the list, unlinks the exact type pointer, clears `next`, drops the write lock, and waits for RCU readers with `synchronize_rcu()`.

Lookup through `get_fs_type()` strips an optional subtype suffix after a dot, searches with `__get_fs_type()`, and attempts `request_module("fs-%.*s", ...)` if not present. If the original name had a subtype but the filesystem lacks `FS_HAS_SUBTYPE`, the module reference is released and lookup fails.

## Dependencies
Dependencies include module reference counting, rwlocks, procfs, seq_file, kmod autoloading, fs parameter validation, user-copy helpers, and the VFS `struct file_system_type` contract.

## Integration Points
Filesystem modules call `register_filesystem()` and `unregister_filesystem()`. Mount code calls `get_fs_type()`. `/proc/filesystems` exposes the registry, and legacy `sysfs(2)` can return index, name, or max index when configured.

## Risks
Risks include unregistering while readers still hold list pointers, unloading a module without dropping registry membership, duplicate names, unsupported subtype syntax, and stale module references. The code uses a lock plus module refs for stable access and an RCU grace period after unlink.

## Test/Build Signals
Build signals include exported registration and lookup symbols. Runtime signals include `-EBUSY` for duplicate or already-linked registration, `-EINVAL` for unregistering a missing filesystem or invalid parameters, `/proc/filesystems` output, and module autoload warnings if a module request succeeds but no type appears.
