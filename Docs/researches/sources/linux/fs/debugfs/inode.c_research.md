# Research: sources/linux/fs/debugfs/inode.c

## Purpose
Implements the debugfs filesystem lifecycle: mount option parsing, superblock setup, inode allocation, file/directory/symlink/automount creation, lookup, removal, rename, lockdown-sensitive setattr, and initialization.

## Important APIs/Data Structures
Exports `debugfs_lookup`, `debugfs_create_file_full`, `debugfs_create_file_short`, `debugfs_create_file_unsafe`, `debugfs_create_file_size`, `debugfs_create_dir`, `debugfs_create_automount`, `debugfs_create_symlink`, `debugfs_remove`, `debugfs_lookup_and_remove`, `debugfs_change_name`, and `debugfs_initialized`.

Key state includes global `debugfs_mount`, `debugfs_mount_count`, `debugfs_registered`, `debugfs_enabled`, `debugfs_inode_cachep`, per-superblock `struct debugfs_fs_info`, and per-inode `struct debugfs_inode_info`. Dentry operations provide `.d_release` for freeing `debugfs_fsdata` and `.d_automount` for automount entries.

## Control Flow
Initialization parses the early `debugfs=` parameter, creates `/sys/kernel/debug`, creates the debugfs inode cache, registers the filesystem, and marks debugfs registered. Mounting allocates `debugfs_fs_info`, parses `uid`, `gid`, `mode`, and `source`, fills a single superblock with `simple_fill_super`, installs debugfs super/dentry operations, sets `DCACHE_DONTCACHE`, and applies root ownership/mode options.

Creation starts with `debugfs_start_creating`, which checks enablement/registration, pins the filesystem, resolves the root parent if needed, and reserves a dentry through simplefs helpers. File creation allocates an inode, stores caller data in `i_private`, stores real fops or short fops in `DEBUGFS_I(inode)`, assigns proxy fops from `file.c`, persists the dentry, and emits fsnotify. Directory, symlink, and automount creation use the same start/end pattern with type-specific inode operations.

Removal calls `simple_recursive_removal` with `remove_one`; regular files first run `__debugfs_file_removed`, which observes `debugfs_fsdata`, drains active users, triggers registered cancellations, and waits for completions. Renaming formats a new name, looks up the target, acquires VFS rename state, moves the dentry with `d_move`, and emits fsnotify.

## Dependencies
Depends on VFS fs_context and simplefs helpers, config-free mount parsing, kobject sysfs mount-point creation, security lockdown, fsnotify, dcache APIs such as `d_make_persistent`, `d_make_discardable` through removal helpers, and proxy fops declared in `debugfs/internal.h` and defined in `file.c`.

## Integration Points
This is the public debugfs namespace provider used by kernel subsystems and drivers. It integrates with `/sys/kernel/debug`, the VFS mount API, security lockdown policy, and debugfs file proxies that enforce removal safety.

## Risks
Debugfs creation APIs intentionally tolerate errors because callers often ignore them; error returns must remain stable. Filesystem pin/release counts must balance across creation failures and recursive removal. Removal safety depends on memory barriers around `d_fsdata` and `d_unlinked` visibility. Lockdown uses mode and operation heuristics, so setattr and open policy must remain consistent.

## Test/Build Signals
Build signals include filesystem registration when `CONFIG_DEBUG_FS=y` and all exported debugfs APIs resolving. Runtime signals include `debugfs=off` preventing initialization, mount options changing root mode/uid/gid, recursive removal draining active operations, `debugfs_lookup_and_remove` dropping lookup references, and `debugfs_change_name` preserving parent and fsnotify behavior.
