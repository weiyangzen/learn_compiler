# Research: sources/linux/init/do_mounts.c

## Purpose
`do_mounts.c` implements early root filesystem selection and mounting. It parses root-related boot parameters, waits for devices, loads initrd support, mounts block/network/nodev roots, mounts devtmpfs, and pivots from rootfs into the selected root.

## Important APIs/data structures
- Globals: `root_mountflags`, `ROOT_DEV`, saved `root=` name, `root_wait`, `root_mount_data`, `root_fs_names`, and `root_delay`.
- Boot setup handlers parse `ro`, `rw`, `root=`, `rootwait`, `rootwait=`, `rootflags=`, `rootfstype=`, and `rootdelay=`.
- Mount helpers: `do_mount_root()`, `mount_root_generic()`, `mount_root()`, `mount_block_root()`, and `mount_nodev_root()`.
- Discovery helpers: `parse_root_device()`, `wait_for_root()`, and `split_fs_names()`.
- Rootfs setup: `init_rootfs()` and `rootfs_fs_type`.

## Control flow
`prepare_namespace()` optionally delays, waits for device probing, starts MD setup, parses `root=`, loads initrd, waits for root if requested, mounts the selected root type, mounts devtmpfs, then pivots and unmounts the old rootfs. Mount attempts iterate requested or registered filesystems, retry read-only after write failure, and panic with partition/filesystem diagnostics on failure.

## Dependencies
It depends on block-device lookup, NFS/CIFS root helpers when enabled, initrd loading, driver probing, async synchronization, VFS init syscalls, devtmpfs, rootfs ramfs/tmpfs, and RAID autodetect.

## Integration points
This file is the bridge between boot command line, device discovery, legacy initrd, block/network filesystem mounting, and the initial namespace used before userspace init runs.

## Risks
Invalid `root=` disables `rootwait` only for syntax errors. Waiting for probes can add long boot delays. Mount diagnostics must not hide the distinction between missing device and bad filesystem. Rootfs tmpfs selection depends on no explicit root or `rootfstype=tmpfs`.

## Test/build signals
Runtime signals include `VFS: Mounted root ...`, rootwait messages, printed partitions on failure, and `VFS: Pivoted into new rootfs`. Build paths vary with `CONFIG_BLOCK`, `CONFIG_ROOT_NFS`, and `CONFIG_CIFS_ROOT`.
