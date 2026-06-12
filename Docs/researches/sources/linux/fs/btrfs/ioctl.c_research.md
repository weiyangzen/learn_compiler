# Research: sources/linux/fs/btrfs/ioctl.c

## Purpose
This file is the Btrfs user-control plane. It implements the main `btrfs_ioctl()` dispatcher, compatibility ioctl handling, VFS file-attribute translation, subvolume and snapshot management, device add/remove/resize/replace, tree and inode lookup ioctls, scrub, balance, quota/qgroup operations, filesystem labels/features, send/receive metadata updates, encoded I/O, io_uring encoded commands, subvolume deletion waits, and forced shutdown.

## Important APIs/Data Structures
- Public entry points are `btrfs_ioctl`, `btrfs_compat_ioctl`, `btrfs_fileattr_get`, `btrfs_fileattr_set`, `btrfs_ioctl_get_supported_features`, `btrfs_sync_inode_flags_to_i_flags`, `btrfs_update_ioctl_balance_args`, `btrfs_uring_cmd`, and `btrfs_uring_read_extent_endio`.
- 32-bit ABI shims include `btrfs_ioctl_received_subvol_args_32`, `btrfs_ioctl_send_args_32`, and `btrfs_ioctl_encoded_io_args_32`.
- Subvolume creation uses `btrfs_ioctl_vol_args`, `btrfs_ioctl_vol_args_v2`, `btrfs_qgroup_inherit`, `btrfs_pending_snapshot`, `btrfs_root_item`, and temporary block reservations.
- Search and lookup ioctls use `btrfs_ioctl_search_key`, `btrfs_ioctl_search_header`, `btrfs_ioctl_ino_lookup_args`, `btrfs_ioctl_ino_lookup_user_args`, and root-ref/backref items.
- Encoded I/O uses `btrfs_ioctl_encoded_io_args`, `struct iov_iter`, synchronous `kiocb`s, and io_uring private state in `btrfs_uring_encoded_data`, `btrfs_uring_priv`, and `io_btrfs_cmd`.

## Control Flow
`btrfs_ioctl()` converts the file to `inode`, `fs_info`, and `root`, then switches on the ioctl command. Read-only information commands copy structured results back to userspace, while mutating commands generally check capabilities or ownership, call `mnt_want_write_file()`, validate userspace structures, start transactions or exclusive operations, invoke the relevant Btrfs subsystem, and finally drop write access and free copied arguments.

File attributes flow through `btrfs_fileattr_get()` and `btrfs_fileattr_set()`. Internal inode flags are translated to VFS `FS_*_FL` flags, validated for unsupported combinations, checked for zoned compatibility, optionally updated in the compression property, then persisted through a transaction and synchronized to `inode->i_flags`.

Subvolume and snapshot creation validates names, write access, qgroup inheritance, parent permissions, and source ownership. Plain subvolumes allocate a new root item and root block inside one transaction; snapshots force pending delalloc and ordered extents to finish before committing a pending snapshot through transaction commit.

Device, scrub, balance, and quota ioctls use capability checks and subsystem-specific locks. Resize, device remove, balance, and device replace coordinate through Btrfs exclusive-operation state so relocation-like operations do not overlap incorrectly.

Encoded read/write ioctls import user iovecs, validate encoded metadata, verify the requested range, and delegate to encoded read/write helpers. The io_uring variants preserve command state across `-EAGAIN` reissue and complete asynchronous encoded reads in task work after extent I/O completion.

## Dependencies
The file depends heavily on Linux VFS, mount write accounting, credentials/capability checks, `copy_{from,to}_user`, compat pointers, io_uring command APIs, fileattr/fsverity helpers, writeback, and iovec import. Btrfs dependencies span root/tree transactions, inode flags, qgroups, volumes, device replacement, scrub, balance, send, backrefs, tree search, defrag, compression, root tree updates, uuid tree updates, ordered extents, and shutdown/freezing helpers.

## Integration Points
- `ioctl.h` exports the public prototypes used by file operations and io_uring command registration.
- VFS fileattr hooks call `btrfs_fileattr_get/set`; verity ioctls are forwarded to generic fsverity helpers.
- Tree-search and path lookup ioctls expose selected btree/root-ref information to userspace tools.
- Subvolume operations integrate with qgroup inheritance, UUID tree records, root references, orphan cleanup, fsnotify, dcache instantiation/removal, and delayed subvolume deletion state.
- Device operations integrate with `volumes.c`, exclusive operation state, relocation cancellation, and block-device references.
- Balance, scrub, and qgroup ioctls are thin validated front ends over their subsystem implementations.
- Encoded I/O integrates with Btrfs compressed extent read/write code and with io_uring task-work completion.

## Risks
- This is a large ABI boundary; missed reserved-bit checks, compat layout mismatches, or wrong copy sizes can create permanent userspace-visible behavior or memory-safety bugs.
- Mutating ioctls must pair every successful `mnt_want_write_file()` with `mnt_drop_write_file()` and must finish or restore exclusive-operation state on all exits.
- Subvolume deletion by ID and idmapped mounts are sensitive permission boundaries; the code restricts remote deletion through idmapped mounts.
- Search ioctls intentionally fault in user buffers and use nofault copies to avoid livelock; changes can regress large-buffer behavior or expose partial btree items incorrectly.
- Snapshot and resize paths coordinate delalloc, ordered extents, qgroups, transactions, and exclusive operations; early returns can leak reservations or leave state inconsistent.
- io_uring encoded reads can return to userspace with inode and extent locks held until task-work completion, so cleanup and lockdep annotations must stay paired.

## Test/Build Signals
- Build coverage requires `CONFIG_COMPAT`, `CONFIG_64BIT`, `CONFIG_PRINTK`, fsverity, and io_uring command configurations to compile their guarded paths.
- Userspace regression coverage should exercise all ioctl families through btrfs-progs style calls, including malformed names, reserved flags, short buffers, compat commands, and permission failures.
- Subvolume tests should cover create/snapshot/delete by name and ID, readonly flag toggling during send, qgroup inheritance, orphan cleanup, and deletion wait modes.
- Device tests should cover resize syntax, add/remove/cancel, exclusive-operation conflicts, cloned temp-fsid rejection, and extent-tree-v2 unsupported paths.
- Encoded I/O tests should cover compressed reads/writes, zero-length iovecs, invalid encoded metadata, compat layouts, io_uring nonblocking reissue, and asynchronous read cleanup.
