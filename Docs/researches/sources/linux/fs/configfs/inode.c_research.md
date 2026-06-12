# Research: sources/linux/fs/configfs/inode.c

## Purpose
This file provides configfs inode creation, persistent inode attribute handling, and dentry dropping for attributes.

## Important APIs/Data Structures
- `configfs_setattr()` applies VFS attribute changes and mirrors persistent values into `configfs_dirent::s_iattr`.
- `configfs_new_inode()` creates a ramfs-backed inode with default or stored attributes.
- `configfs_create()` creates an inode for a dentry and updates the parent timestamps.
- `configfs_get_name()` maps a dirent to its visible name.
- `configfs_drop_dentry()` unhashes and unlinks an instantiated attribute dentry.

## Control Flow
When attributes are first changed, `configfs_setattr()` allocates an `iattr` snapshot on the dirent, initializes defaults, calls `simple_setattr()`, then copies changed uid/gid/timestamps/mode back to the snapshot. Mode changes also handle setgid stripping when the caller lacks group/capability rights.

`configfs_create()` rejects missing or already-positive dentries, creates a new inode from the dirent state, updates parent times, and assigns lockdep class for nested default groups when enabled.

## Dependencies
It depends on VFS inode/dentry helpers, ramfs address operations, capability checks, lockdep, and configfs internal dirent definitions.

## Integration Points
Directory and symlink code call `configfs_create()` to instantiate directories, links, and attribute files. File and dir code use `configfs_get_name()` and `configfs_drop_dentry()` during lookup, readdir, detach, and unlink.

## Risks
Persistent `s_iattr` lifetime is tied to dirent lifetime; leaks or premature frees affect chmod/chown persistence. Lockdep class depth is only best-effort for very deep default-group nesting. `configfs_drop_dentry()` assumes the parent inode lock is held.

## Test/Build Signals
Validate chmod/chown/timestamp persistence across dentry eviction and lookup, lockdep-clean default-group recursion, attribute dentry dropping during rmdir, and correct inode modes for directories, regular attributes, binary attributes, and symlinks.
