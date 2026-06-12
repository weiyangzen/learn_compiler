# Research: sources/linux/fs/ext4/ioctl.c

## Purpose
This file implements ext4-specific ioctl handling and related file attribute operations. It bridges userspace controls to ext4 internals for inode generation, online resize, extent movement, delayed allocation flushing, bootloader inode swapping, trim, encryption, verity, extent-status cache queries, forced shutdown, journal checkpointing, filesystem label/UUID updates, tune-superblock parameter access, and superblock overhead updates.

## Important APIs and Data Structures
The main entry points are `ext4_ioctl()`, `ext4_compat_ioctl()`, `ext4_fileattr_get()`, `ext4_fileattr_set()`, `ext4_force_shutdown()`, and `ext4_update_overhead()`. The internal dispatcher is `__ext4_ioctl()`, which switches on `FS_IOC_*`, `FITRIM`, and `EXT4_IOC_*` command values.

Superblock mutation is abstracted with `ext4_update_sb_callback`, used by `ext4_sb_setlabel()`, `ext4_sb_setuuid()`, `ext4_sb_setparams()`, and `set_overhead()`. `ext4_update_superblocks_fn()` coordinates primary and backup superblock writes, using `ext4_update_primary_sb()` and `ext4_update_backup_sb()`.

Inode mutation helpers include `swap_inode_data()`, `ext4_reset_inode_seed()`, `swap_inode_boot_loader()`, `ext4_ioctl_check_immutable()`, `ext4_ioctl_setflags()`, and `ext4_ioctl_setproject()`. Filesystem-map support uses `struct getfsmap_info`, `ext4_getfsmap_format()`, and `ext4_ioc_getfsmap()`. Tune-superblock support centers on `struct ext4_tune_sb_params` and masks such as `TUNE_OPS_SUPPORTED`, `EXT4_TUNE_SET_*_SUPP`, and `SB_ENC_SUPP_MASK`.

## Control Flow
`ext4_ioctl()` delegates directly to `__ext4_ioctl()`. The dispatcher validates permissions, copies arguments to or from userspace, obtains write access with `mnt_want_write_file()` for mutating commands, and calls the appropriate ext4 subsystem helper. Metadata-changing operations typically start a journal handle, reserve inode or superblock write access, update in-memory fields, mark metadata dirty, and stop the handle.

Label, UUID, tune-superblock, and overhead updates flow through `ext4_update_superblocks_fn()`. That function rejects concurrent online resize via `EXT4_FLAGS_RESIZING`, starts a journal transaction for the primary and at most two backup superblocks, then walks backup groups with `ext4_list_backups()`. Additional backup superblocks are updated without a journal after the first two, relying on fsck repair if needed.

`swap_inode_boot_loader()` loads `EXT4_BOOT_LOADER_INO`, locks both inodes, validates that the source file is regular, singly linked, writable by owner or capability, not encrypted, not inline, not a swapfile, and not data-journaled. It flushes and invalidates mappings, waits for direct I/O, initializes the bootloader inode if unused, swaps extent or block data plus selected inode attributes, updates generations and checksum seeds, marks both inodes dirty, adjusts quota accounting, and reverts the swap on key failures.

File-attribute setting flows through VFS fileattr state: `ext4_fileattr_set()` masks unsupported user-visible bits, checks immutable restrictions, calls `ext4_ioctl_setflags()` for inode flags, and calls `ext4_ioctl_setproject()` for project quota state. DAX, casefold, journal-data, and extent migration changes have explicit compatibility and sequencing checks.

Online resize commands use `ext4_resize_begin()` and `ext4_resize_end()` around `ext4_group_extend()`, `ext4_group_add()`, or `ext4_resize_fs()`, reject bigalloc where unsupported, flush the journal when present, and register lazy inode-table initialization after successful group growth when applicable.

## Dependencies
The file depends on VFS inode, dentry, mount write, fileattr, compat ioctl, user-copy, quota, fscrypt, fsverity, block device, buffer head, and capability APIs. Its ext4 dependencies include journaling through `ext4_jbd2.h` and JBD2, resize helpers, extent migration and movement, delayed allocation, extent-status cache, preallocation discard, superblock checksum helpers, group descriptor helpers, fsmap conversion and query helpers, feature-bit helpers, lazy inode-table initialization, and tracepoints.

It also depends on concurrency primitives such as inode locks, buffer locks, data semaphores, blockgroup locks through called helpers, `filemap_invalidate_lock()`, direct-I/O waits, journal update locks, and the `EXT4_FLAGS_RESIZING` and `EXT4_FLAGS_SHUTDOWN` filesystem state bits.

## Integration Points
The exported ioctl entry points are wired into ext4 file operations. Generic VFS ioctls for encryption, verity, labels, fsmap, trim, and file attributes are routed into ext4-specific validation before invoking common fscrypt, fsverity, fsmap, and block-layer APIs.

Superblock update helpers are shared by label, UUID, tune-superblock, and overhead maintenance paths, so changes to their journal or backup-superblock behavior affect multiple userspace-visible operations. `ext4_update_overhead()` integrates computed filesystem overhead from other ext4 code with the same on-disk superblock update pipeline.

The forced shutdown path integrates with JBD2 abort handling, block-device freeze/thaw, mount option state, ext4 error reporting, and `fserror_report_shutdown()`. Resize paths integrate with fast-commit ineligibility markers and journal flushing so post-resize metadata is committed coherently.

## Risks
Many operations take userspace pointers and mutate persistent metadata, so validation errors must return before write access, journal handles, or locks leak. The superblock update path intentionally journals only the primary and two backups; a crash during unjournaled backup updates can leave backups stale until fsck repairs them.

Concurrency is a central risk. Superblock modification must not race online resize, inode flag changes must coordinate with direct I/O and dirty page writeback when setting immutable state, and bootloader swaps must lock two inodes while also coordinating mapping invalidation, direct I/O, data semaphores, quota transfer, and journal rollback.

Feature compatibility checks are delicate. UUID changes are rejected with checksum features unless checksum seed support is present, stable inodes block UUID changes, tune-superblock feature editing only allows a limited feature set, casefold enabling requires encoding setup, and DAX flag transitions are blocked against mutually exclusive inode states. Incorrect relaxation could create mounts that older or current ext4 code cannot interpret safely.

The compat ioctl table maps legacy 32-bit reserved-size commands even though the main dispatcher has no matching visible cases in this file, so callers of those commands may still receive the default unsupported result. This should be considered when auditing ABI expectations.

## Test and Build Signals
Build coverage requires `CONFIG_EXT4_FS`, with additional paths gated by `CONFIG_COMPAT` and `CONFIG_QUOTA`. Successful compilation signals that ioctl command constants, feature masks, fsuuid, tune-superblock structures, fsmap structures, fscrypt/fsverity hooks, and JBD2 interfaces are in sync.

Runtime test signals include xfstests or ioctl-focused tests for `chattr`/fileattr flag changes, project quota transfers, online resize commands, `FITRIM`, fsmap enumeration, forced shutdown modes, checkpoint flags including discard and zeroout validation, label and UUID get/set, tune-superblock feature edits, and bootloader inode swapping. Error-path tests should cover missing capabilities, read-only or unsupported features, invalid userspace structures, metadata checksum restrictions, immutable-file restrictions, and journal abort behavior.
