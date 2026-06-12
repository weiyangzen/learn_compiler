# Research: sources/linux/fs/ext4/super.c

## Purpose

`super.c` is the central ext4 superblock, mount, remount, unmount, module-init, and filesystem-operation implementation. It wires ext4 into the VFS through `file_system_type`, `fs_context_operations`, `super_operations`, export operations, quota operations, and optional ext2/ext3 compatibility registrations. It also owns core mount-time validation, superblock checksum handling, journal loading, error recording, lazy inode-table initialization, per-superblock resource allocation, feature compatibility checks, statfs accounting, sync/freeze/unfreeze behavior, and teardown.

## Important APIs/Data Structures

- `ext4_context_ops`, `ext4_fs_type`, `ext2_fs_type`, and `ext3_fs_type` connect parsing, tree creation, remount, context cleanup, and block-super teardown to the VFS.
- `struct ext4_fs_context` stores parsed mount parameters before they are validated and applied to `struct ext4_sb_info`.
- `ext4_param_specs[]`, `ext4_mount_opts[]`, and the `Opt_*` enum define accepted mount options, option value types, option-to-bit mappings, compatibility flags, and ext4/ext3/ext2 restrictions.
- `ext4_sops` is the superblock operation table for inode allocation/freeing, writeback, sync, freeze, statfs, options display, shutdown, and quota hooks.
- `ext4_export_ops` supports NFS file handles via `ext4_nfs_get_inode()`, `ext4_fh_to_dentry()`, `ext4_fh_to_parent()`, and `ext4_nfs_commit_metadata()`.
- Superblock and group descriptor helpers include `ext4_superblock_csum()`, `ext4_superblock_csum_set()`, `ext4_group_desc_csum_verify()`, block/inode bitmap accessors, free counter accessors, and timestamp packing helpers.
- Mount/setup entry points include `ext4_init_fs_context()`, `ext4_get_tree()`, `ext4_fill_super()`, `__ext4_fill_super()`, `ext4_reconfigure()`, and `__ext4_remount()`.
- Journal-related APIs include `ext4_load_journal()`, `ext4_load_and_init_journal()`, `ext4_init_journal_params()`, `ext4_force_commit()`, `ext4_sync_fs()`, `ext4_freeze()`, and `ext4_unfreeze()`.
- Error APIs exported to the rest of ext4 include `__ext4_error()`, `__ext4_error_inode()`, `__ext4_error_file()`, `__ext4_std_error()`, `__ext4_warning()`, `__ext4_warning_inode()`, `__ext4_msg()`, and `ext4_mark_group_bitmap_corrupted()`.
- Resource management centers on `struct ext4_sb_info`, `struct ext4_inode_info`, `struct ext4_lazy_init`, `struct ext4_li_request`, group descriptor buffer arrays, flex group arrays, percpu counters, timers, workqueues, xattr caches, and the ext4 inode slab cache.

## Control Flow

Module initialization starts at `ext4_init_fs()`. It initializes extents-status, pending trees, post-read processing, page-IO, system-zone tracking, sysfs/procfs support, mballoc, inode cache, fast-commit dentry cache, optional ext2/ext3 registrations, and finally registers `ext4_fs_type`. `ext4_exit_fs()` reverses this order and stops lazy-init state before unregistering filesystems and caches.

New mounts allocate a filesystem context via `ext4_init_fs_context()`. `ext4_parse_param()` maps each mount parameter into `struct ext4_fs_context`, while `parse_options()` handles comma-separated superblock-stored options. The path through `ext4_get_tree()` calls `get_tree_bdev()` and `ext4_fill_super()`, which allocates `ext4_sb_info`, chooses the logical superblock, and delegates to `__ext4_fill_super()`.

`__ext4_fill_super()` is the main mount pipeline: read and validate the on-disk superblock; initialize checksums, default options, inode geometry, encoding, feature compatibility, block-group metadata, hash info, cluster geometry, timers, and group descriptors; attach operation tables; load/recover the journal or reject journal-only options when no journal exists; create xattr caches and workqueues; read the root inode; mark/setup the mounted superblock; initialize block validity, extents, percpu counters, mballoc, flex groups, lazy initialization, orphan metadata, quotas, orphan cleanup, rate limits, and sysfs. The many `failed_mount*` labels unwind only resources initialized before the failure point.

Remount starts at `ext4_reconfigure()`, validates the new context, and calls `__ext4_remount()`. The remount path snapshots old mount state, applies options under writepages exclusion, checks incompatible mode transitions, handles read-write/read-only transitions, journal state, quota suspension/resume, block-validity setup, lazy-init updates, MMP start/stop, and restores old settings on failure.

Unmount reaches `ext4_put_super()` through `ext4_sops`. It unregisters sysfs early, unregisters lazy-init work, disables quotas, destroys workqueues and orphan metadata, destroys or flushes the journal path, unregisters shrinkers, stops timers and MMP, commits a clean superblock when possible, releases group/flex metadata, counters, xattr caches, journal device references, encoding state, encryption dummy policy, and the `ext4_sb_info`.

Error flow is centralized by `ext4_handle_error()`. The public error wrappers log, rate-limit, report to fs-error infrastructure, save first/last error details, abort the journal or mark emergency read-only depending on mount policy, and write superblock error state either immediately or through `update_super_work()`.

## Dependencies

This file depends heavily on Linux VFS, block-device, buffer-head, fs-context, quota, exportfs, unicode, DAX, kthread/freezer, ratelimit, workqueue, procfs/sysfs, and jbd2 APIs. Internal ext4 dependencies include `ext4.h`, `ext4_extents.h`, `ext4_jbd2.h`, `xattr.h`, `acl.h`, `mballoc.h`, and `fsmap.h`. It calls into ext4 inode, mballoc, extents-status, orphan, fast-commit, xattr, quota, encryption, verity, MMP, and system-zone code through declarations in those headers.

Compile-time options significantly change behavior: `CONFIG_QUOTA`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_FS_DAX`, `CONFIG_UNICODE`, `CONFIG_EXT4_DEBUG`, `CONFIG_EXT4_USE_FOR_EXT2`, and ext2/ext3 module settings all gate option parsing, operations tables, and mount compatibility.

## Integration Points

- VFS mount lifecycle: `init_fs_context`, `get_tree_bdev`, `kill_block_super`, remount, superblock operations, and filesystem registration.
- JBD2: journal loading, feature negotiation, commit callbacks, metadata writes, recovery completion, freeze barriers, and journal abort/error propagation.
- Sysfs/procfs: mount completion calls `ext4_register_sysfs()`, and unmount calls `ext4_unregister_sysfs()`.
- Quotas: mount option parsing, quota sysfile support, journaled quota files, dquot operation hooks, and statfs project-quota limiting.
- fscrypt/fsverity: optional superblock crypto/verity operation tables and dummy encryption mount option validation.
- Block allocator and extents: mballoc initialization/release, flex group accounting, block-validity zones, and extent subsystem initialization.
- NFS export: file handle decoding and metadata commit through `ext4_export_ops`.

## Risks

- The mount pipeline has many partially initialized states; a misplaced cleanup or missing unwind can leak buffer heads, caches, workqueues, or journal references.
- Remount changes occur under narrow constraints. Changing DAX, data journaling, delayed allocation, quotas, journal checksum, or block-validity state incorrectly can race writeback or create inconsistent semantics.
- Error handling must not recurse into unsafe journal paths. The direct-superblock fallback in `update_super_work()` is a last-resort path and can mask deeper ordering problems.
- Feature compatibility checks are high risk because read-only compatible, incompatible, ext2/ext3 compatibility, DAX, encryption, casefold, and bigalloc rules all interact at mount time.
- Group descriptor, superblock checksum, and geometry validation directly protect against mounting corrupt devices; relaxing them can produce metadata writes outside valid ranges.
- Lazy inode-table initialization and MMP use global/shared background state. Lock ordering around `ext4_li_mtx`, `s_umount`, journal locks, and freeze protection must remain intact.

## Test/Build Signals

- Build coverage should include configurations with and without quota, encryption, verity, DAX, unicode/casefold, ext2 compatibility, ext3 compatibility, and ext4 debug.
- Mount tests should cover clean mounts, read-only mounts, nojournal mounts, external journal mounts, recovery-needed mounts, malformed superblocks, invalid group descriptors, and unsupported feature combinations.
- Remount tests should cover read-only to read-write, read-write to read-only, option rollback on failure, journal option rejection, quota transitions, DAX option restrictions, and `data=journal` conflicts.
- Runtime signals include kernel log messages from `ext4_msg()`/warnings/errors, sysfs registration success, `/proc/fs/ext4/<dev>/options`, statfs output, orphan cleanup, and journal recovery completion messages.
- Fault-injection and corrupt-image tests are especially valuable for checksum validation, error state persistence, emergency read-only behavior, and mount cleanup labels.
