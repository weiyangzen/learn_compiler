# Research: sources/linux/fs/nfs/namespace.c

## Purpose
`namespace.c` handles NFS namespace crossing and automount behavior. It reconstructs server paths, creates submounts when an NFS dentry represents a server-side mountpoint or referral, and manages expiry of automounted NFS mountpoints.

## Important APIs/Data Structures
- `nfs_path()` reconstructs a server pathname from a dentry and root dentry `d_fsdata`.
- `nfs_d_automount()` creates a submount filesystem context from an encountered NFS mountpoint.
- `nfs_do_submount()` clones a server representation and calls `vfs_get_tree()`.
- `nfs_submount()` re-lookups the mountpoint and delegates to `nfs_do_submount()`.
- `nfs_mountpoint_inode_operations` and `nfs_referral_inode_operations` provide getattr/setattr behavior.
- `nfs_mountpoint_expiry_timeout` controls delayed automount expiry.

## Control Flow
`nfs_path()` walks dentries under RCU and `rename_lock`, prepending path components into a caller buffer and retrying if a rename races. Automount opens a submount fs context, copies credential/net namespace/server details from the parent, inherits selected superblock flags and block size, calls version-specific `submount()`, then creates a VFS mount and schedules expiry. `nfs_submount()` performs an RPC lookup to refresh attributes and selected security flavor before cloning the server.

## Dependencies
The file depends on Linux dcache, mount, fs context, VFS, module parameter, SunRPC client, and NFS core helpers. It uses the NFS version registry from `nfs.h` and the shared context declarations from `internal.h`.

## Integration Points
Version operation tables such as `nfs_v3_clientops` point `.submount` at `nfs_submount`. Mountpoint/referral inode operations are used by NFS directory/inode code outside this subset. `/proc/mounts` and mount display paths can call `nfs_path()` through `nfs_devname()`.

## Risks
Path reconstruction is sensitive to buffer length, rename races, and root dentry `d_fsdata`; missing `d_fsdata` triggers `WARN_ON(1)`. Automount code manipulates fs context credentials, net namespace, and `s_umount`, so error exits must release context state correctly. Expiry timeout conversion clamps large values and disables expiry for nonpositive values.

## Test/Build Signals
Runtime signals include crossing NFS server-side mountpoints, referral/submount creation, mount expiry after the configured timeout, `nfs_mountpoint_expiry_timeout` sysfs/module parameter behavior, and correct path strings in mount displays. Build signals include exported symbols `nfs_path`, `nfs_do_submount`, and `nfs_submount`.
