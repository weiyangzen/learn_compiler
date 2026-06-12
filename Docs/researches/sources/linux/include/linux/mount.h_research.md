# Research: sources/linux/include/linux/mount.h

## Purpose
`mount.h` declares the kernel VFS mount object, mount flags, and core helpers for mount lifetime, write access, creation, expiry, and unmount checks.

## Important APIs/Data Structures
It defines `enum mount_flags` and `struct vfsmount` with root dentry, superblock, flags, and mount idmap. Helpers include `mnt_idmap()`, write access functions, `mntget()`/`mntput()`, short-term and internal clone helpers, read-only/suid checks, filesystem-context mount helpers, kernel mount/unmount helpers, expiry functions, mountpoint tests, path collection helpers, and `do_mount()`.

## Control Flow
Mount creation uses fs contexts or filesystem types to produce `vfsmount` objects, callers take references with `mntget()` and drop them with `mntput()`, write paths bracket modifications with `mnt_want_write()`/`mnt_drop_write()`, and unmount/expiry paths test whether trees can be detached.

## Dependencies
It depends on basic types and memory barriers, and forward-declares VFS structures such as superblocks, dentries, paths, files, mount idmaps, filesystem types, and fs contexts.

## Integration Points
Used throughout VFS path walking, mount syscalls, internal kernel mounts, filesystem drivers, idmapped mounts, expiry/autofs logic, and network filesystem mount helpers.

## Risks
Ignoring mount write access can mutate read-only mounts. Mount flag locks prevent user changes and must be respected. `mnt_idmap()` pairs with release-store updates, so ad hoc access can race idmap changes.

## Test/Build Signals
Build signals include VFS and filesystem configurations. Runtime signals include mount/remount/unmount tests, read-only write rejection, nosuid/noexec/nodev enforcement, idmapped mount behavior, and mount expiry.
