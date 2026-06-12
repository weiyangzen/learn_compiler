# Research: sources/linux/fs/btrfs/super.c

## Purpose

`super.c` is the Btrfs VFS and module entry point. It parses mount parameters, creates and reconfigures filesystem contexts, opens devices, fills the superblock, mounts subvolumes, exposes superblock operations, handles sync/freeze/statfs/device-removal callbacks, implements `/dev/btrfs-control`, and sequences module initialization and teardown.

## Important APIs and Data Structures

- `struct btrfs_fs_context` stores parsed mount state: subvolume name/id, inline extent limit, commit interval, metadata ratio, thread pool size, mount option bits, compression type/level, and a refcount for duplicated contexts.
- `btrfs_fs_parameters[]` is the new mount API parameter table for Btrfs mount options, rescue options, and debug-only options.
- `btrfs_parse_param()` translates parsed parameters into `btrfs_fs_context` and `fc->sb_flags`.
- `btrfs_check_options()` validates option combinations against read-only requirements, free-space-tree constraints, block-group-tree constraints, and zoned restrictions.
- `btrfs_set_free_space_cache_settings()` derives free-space-cache mode from user options and on-disk state.
- `btrfs_get_subvol_name_from_objectid()` reconstructs a subvolume path by walking root backrefs and inode refs.
- `btrfs_fill_super()` initializes VFS superblock fields and calls `open_ctree()`.
- `btrfs_sync_fs()` flushes btree mappings for nonblocking sync or commits/starts a transaction for blocking sync.
- `btrfs_reconfigure()` handles remounts, including read-only/read-write transitions, thread-pool resizing, option restoration on failure, and one-shot option cleanup.
- `btrfs_statfs()` computes filesystem statistics from space infos, block reserves, readonly groups, and simulated data chunk availability.
- `btrfs_get_tree_subvol()` and `mount_subvol()` implement initial mount and subvolume-root selection.
- `btrfs_super_ops`, `btrfs_fs_context_ops`, `btrfs_fs_type`, `btrfs_ctl_fops`, and `btrfs_misc` register VFS and miscdevice callbacks.
- `mod_init_seq[]` orders subsystem initialization and records matching exit functions.

## Control Flow

Mount setup starts in `btrfs_init_fs_context()`, which allocates `btrfs_fs_context`, installs `btrfs_fs_context_ops`, sets defaults, and enables ACL or inode-version flags. Each mount option is parsed by `btrfs_parse_param()`, which updates option bits and typed values, including compression settings, rescue flags, free-space-cache mode, discard mode, subvolume selection, and device scanning.

`btrfs_get_tree()` delegates to `btrfs_get_tree_subvol()`. That function allocates a provisional `btrfs_fs_info`, duplicates the filesystem context, installs the provisional fs_info on the duplicate context, and calls `btrfs_get_tree_super()`. `btrfs_get_tree_super()` scans the source device, finds or creates the anonymous superblock with `sget_fc()`, opens devices for the first mount, applies device-specific defaults, fills the superblock, and returns a root dentry for the top-level mount.

After the top-level mount exists, `btrfs_get_tree_subvol()` handles compatibility reconfiguration for read-write subvolume mounts over a read-only superblock, creates a temporary VFS mount, and calls `mount_subvol()`. `mount_subvol()` resolves the default subvolume or objectid-derived path if needed, calls `mount_subtree()`, then verifies that the dentry is a subvolume inode and that a requested objectid matches the mounted root.

Remount/reconfigure starts by copying live settings into an old context, optionally preserving options for bind-mount style reconfiguration, syncing the filesystem, setting the remounting state bit, validating options and features, applying new settings, and resizing workqueues. It then performs RO or RW transitions through `btrfs_remount_ro()` or `btrfs_remount_rw()`. On success it emits option changes, wakes the transaction thread, cleans up defrag/discard/cache transitions, clears one-shot options, and clears the remounting bit. On failure it restores the old context.

The superblock operation table routes VFS callbacks to Btrfs handlers. Sync commits transactions; statfs calculates capacity; freeze commits the current transaction and marks frozen; unfreeze re-reads device superblocks to detect unexpected modification before clearing frozen state; `remove_bdev` marks missing devices and checks degradability; `shutdown` forces shutdown; shrinker callbacks reclaim extent maps.

Module initialization runs `mod_init_seq[]` in order, from properties/sysfs/compression/cache setup through miscdevice registration, sanity tests, and filesystem registration. Teardown walks the same sequence backward for entries that initialized successfully, then cleans up filesystem UUID state.

## Dependencies

This file includes many kernel VFS, mount, block-device, module, parser, statfs, miscdevice, security, and tracing headers. Btrfs dependencies include disk IO, transactions, inodes, direct IO, properties, xattrs, bio, export, compression, device replace, free-space cache, backrefs, space info, sysfs, zoned mode, tests, block groups, discard, qgroups, raid56, fs internals, accessors, defrag, directory items, ioctl, scrub, verity, super helpers, and extent tree definitions.

## Integration Points

- VFS mount infrastructure uses `btrfs_fs_type`, `btrfs_fs_context_ops`, `btrfs_super_ops`, and `btrfs_kill_super()`.
- Device discovery and multi-device state integrate through `btrfs_scan_one_device()`, `btrfs_open_devices()`, uuid mutex protection, and `/dev/btrfs-control` ioctls.
- Disk format and tree setup are delegated to `open_ctree()` and `close_ctree()`.
- Mount option bits feed allocation, compression, discard, free-space-cache, rescue, checksum, tree-log, SSD, qgroup, and zoned behavior elsewhere.
- `space-info.c` contributes statfs inputs through the filesystem space-info list and readonly block-group accounting.
- Workqueue sizing affects Btrfs worker pools for generic work, delalloc, caching, endio, freespace, and delayed work.
- Module init ties together Btrfs subsystem caches, biosets, transaction machinery, extent maps, ordered data, delayed inodes/refs, sysfs, sanity tests, and filesystem registration.

## Risks

- Mount option interactions are stateful. Compression clears nodatacow/nodatasum, nodatacow clears compression and sets nodatasum, and rescue options require read-only mounts.
- One-shot options such as backup root and clear cache must be cleared after mount/remount so they do not persist into show-options or later remount state.
- Subvolume mounting relies on a duplicated fs_context and careful ownership transfer of `source`, `fs_private`, provisional `fs_info`, and `vfsmount` references. Reference mistakes can leak or double-free context state.
- RO/RW remount transitions are constrained by filesystem error state, missing devices, tree-log replay requirements, cleaner activity, delayed iputs, qgroup rescan, scrub, balance, and discard workers.
- `btrfs_statfs()` is intentionally approximate and pessimistic for mixed RAID profiles; changes can misreport available space or overpromise metadata availability.
- Freeze/unfreeze assumes device superblocks do not change while frozen; unfreeze detects mismatches and forces filesystem error handling while still allowing VFS thaw.
- Module init sequence ordering matters. Later subsystems depend on earlier caches, sysfs, compression, transaction, extent, bio, and miscdevice setup; teardown must remain reverse ordered.

## Test/Build Signals

- Mount option tests should cover compression variants and levels, discard modes, free-space-cache modes, rescue options, subvol/subvolid, ACL toggling, and invalid combinations.
- Remount tests should cover RW to RO, RO to RW, failed restoration, thread-pool resizing, discard async toggles, and free-space-cache transitions.
- Subvolume mount tests should cover default subvolume lookup, path-derived subvolumes, objectid-derived subvolumes, renamed-subvolume race detection, and mixed ro/rw subvolume mounts.
- Statfs tests should include mixed groups, RAID profiles, readonly block groups, exhausted metadata space, and global block reserve accounting.
- Freeze/unfreeze tests should validate transaction commit on freeze and detection of changed on-disk superblocks before thaw.
- Module build coverage should include debug, assert, experimental, zoned, and fs-verity configuration combinations because option tables and init messages are conditional.
