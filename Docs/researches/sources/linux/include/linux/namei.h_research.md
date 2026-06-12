# Research: sources/linux/include/linux/namei.h

## Purpose
This header declares VFS pathname lookup, path walking, creation/removal setup, rename setup, mount traversal, and related helper APIs. It centralizes the flags and helper routines used by kernel code that resolves or manipulates filesystem paths.

## Important APIs/Data Structures
- Lookup constants include `MAX_NESTED_LINKS`, `MAXSYMLINKS`, `LAST_*`, pathwalk flags `LOOKUP_*`, intent flags such as `LOOKUP_OPEN`/`LOOKUP_CREATE`, and scoping flags such as `LOOKUP_BENEATH` and `LOOKUP_IN_ROOT`.
- Path lookup APIs include `user_path_at()`, `kern_path()`, `kern_path_parent()`, `vfs_path_lookup()`, and `vfs_path_parent_lookup()`.
- Creation/removal helpers include `start_creating*()`, `start_removing*()`, `end_creating()`, `end_creating_keep()`, and `end_removing()`.
- Dentry lookup helpers include `lookup_one*()` and noperm variants.
- Rename helpers include `start_renaming*()` and `end_renaming()`.
- Utility helpers include `mode_strip_umask()`, `nd_jump_link()`, `nd_terminate_link()`, and `retry_estale()`.

## Control Flow
Lookup callers choose flags that shape path walking, such as following symlinks, requiring directories, forcing revalidation, cached-only resolution, or enforcing scoped lookup. Creation/removal flows acquire or look up a child dentry with a `start_*` helper, perform the VFS operation, then release/unlock with the matching `end_*` helper. `retry_estale()` supports a second lookup attempt with `LOOKUP_REVAL` after stale-cache failures.

## Dependencies
The header depends on filesystem, kernel, path, fcntl, errno, and fs-struct headers. It references VFS types such as `struct path`, `struct dentry`, `struct inode`, `struct filename`, `struct qstr`, `struct mnt_idmap`, and `struct renamedata`.

## Integration Points
This is a core VFS integration header. Filesystems, syscall implementations, kernel subsystems opening paths, and security-sensitive path resolution code all depend on these declarations and flags.

## Risks
Incorrect lookup flags can cause security bugs, especially around symlink traversal, mount crossing, magic links, and root/beneath scoping. Start/end helper imbalance can leave dentries locked or referenced. `mode_strip_umask()` behavior depends on POSIX ACL and `SB_I_NOUMASK` state, so creation-mode handling must match filesystem expectations.

## Test/Build Signals
Build signals come from broad VFS users. Runtime tests should cover symlink limits, scoped lookup escape prevention, stale lookup retry, creation/removal locking balance, rename setup/teardown, umask behavior with and without POSIX ACLs, and cached-only lookup failure paths.
