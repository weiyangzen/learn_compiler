# Research: sources/linux/fs/hpfs/super.c

## Purpose
This file implements HPFS superblock management: mount option parsing, block-device mount setup, filesystem dirty/error handling, statfs/ioctl support, inode-cache allocation, remount handling, and module registration for the OS/2 HPFS filesystem.

## Important APIs/Data Structures
- `hpfs_fill_super()` validates on-disk HPFS boot/super/spare sectors, populates `struct hpfs_sb_info`, loads bitmap and codepage metadata, creates the root inode, and installs `s->s_root`.
- `hpfs_error()`, `mark_dirty()`, and `unmark_dirty()` encode HPFS policy for corrupted filesystems, chkdsk marking, panic/remount-ro behavior, and clean unmount.
- `hpfs_statfs()` reports block counts, free bitmap-derived space, dnode availability, fsid, and name length.
- `hpfs_ioctl()` implements `FITRIM` by validating `CAP_SYS_ADMIN`, copying `struct fstrim_range`, and calling `hpfs_trim_fs()`.
- `struct hpfs_fc_context` stores parsed mount/remount settings: uid, gid, umask-derived mode, case folding, extended attributes, checking level, error policy, chkdsk policy, and time shift.
- `hpfs_param_spec`, `hpfs_parse_param()`, `hpfs_reconfigure()`, and `hpfs_show_options()` connect HPFS to the modern `fs_context` mount API.
- `hpfs_sops` wires VFS super operations to HPFS inode allocation, inode eviction, unmount, statfs, and option display.

## Control Flow
Module initialization creates `hpfs_inode_cache`, registers the `hpfs` filesystem type, and tears both down on exit. New mounts enter through `hpfs_init_fs_context()`, which allocates defaults in `struct hpfs_fc_context`; `hpfs_get_tree()` then delegates to `get_tree_bdev()` and `hpfs_fill_super()`.

`hpfs_fill_super()` allocates and attaches `struct hpfs_sb_info`, locks the HPFS superblock mutex, sets 512-byte block size, maps sectors 0, 16, and 17, validates HPFS magic/version fields, fills VFS and HPFS superblock fields, loads hotfix/bitmap/codepage metadata, checks dirty and spare-dnode conditions, marks the disk dirty for writable mounts, and instantiates the root inode with `iget_locked()`, `hpfs_init_inode()`, and `hpfs_read_inode()`. Error paths release mapped buffers, unlock, free the superblock-private allocation, and return `-EINVAL`.

Unmount calls `hpfs_put_super()`, which locks HPFS state, calls `unmark_dirty()` to sync the block device and update the spare block dirty flags, unlocks, and frees `hpfs_sb_info` through RCU. Remount calls `hpfs_reconfigure()`, synchronizes the filesystem, rejects changing `timeshift`, updates runtime options, and marks the volume dirty when transitioning to writable state.

## Dependencies
This file depends on HPFS-local helpers and structures from `hpfs_fn.h`, including sector mapping, bitmap loading, locking, inode initialization, directory-entry lookup, block checking, trimming, and dentry operations. It uses VFS mount APIs (`fs_context`, `get_tree_bdev`, `super_operations`), buffer-head I/O, slab caches, RCU, uid/gid parsing, `seq_file`, `statfs`, and Linux capability/user-copy helpers.

## Integration Points
The VFS reaches HPFS through `hpfs_fs_type`, `hpfs_fc_context_ops`, and `hpfs_sops`. Other HPFS files call `hpfs_error()`, `hpfs_stop_cycles()`, and allocation/stat helper state stored in `hpfs_sb_info`. Userspace observes this file via mount/remount options, `/proc/mounts`, `statfs`, `FITRIM`, and error policy effects such as remount-read-only or panic.

## Risks
Dirty-bit handling is safety-critical: missing `mark_dirty()` or `unmark_dirty()` transitions can lead OS/2 chkdsk to skip a filesystem needing repair or always flag clean filesystems. The mount path has many manually ordered buffer releases, so new early returns must preserve the `bail*` structure. `timeshift` cannot be changed on remount because inode times are interpreted through it. Several checks are gated by the `check=` option; `check=none` deliberately accepts more corruption risk. `hpfs_error()` can mutate `s_flags` to read-only while other operations are active, so callers must expect state changes after reporting corruption.

## Test/Build Signals
Build coverage requires `CONFIG_HPFS_FS` and successful compilation of HPFS-local helpers referenced from this file. Runtime signals include mounting valid and invalid HPFS images, read-only versus read-write mount behavior, remount option display, `errors=continue/remount-ro/panic` behavior under induced corruption, `FITRIM` permission and result-copy paths, `statfs` free-space reporting, and clean module unload after inode-cache RCU draining.
