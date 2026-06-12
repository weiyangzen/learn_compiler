# Research: sources/linux/fs/xfs/libxfs/xfs_inode_util.c

## Purpose
Provides inode utility logic for flag conversion, inheritance at inode creation, inode initialization, AGI unlinked-list maintenance, link count updates, and inode uninitialization.

## Important APIs and Data Structures
Exports `xfs_flags2diflags`, `xfs_flags2diflags2`, `xfs_ip2xflags`, `xfs_get_initial_prid`, `xfs_inode_init`, `xfs_iunlink`, `xfs_iunlink_remove`, `xfs_droplink`, `xfs_bumplink`, and `xfs_inode_uninit`. It uses `struct xfs_icreate_args`, `struct xfs_inode`, `struct xfs_trans`, `struct xfs_perag`, `struct xfs_agi`, and AGI unlinked bucket state.

## Control Flow
Flag conversion maps user-visible `FS_XFLAG_*` values to inode disk flags and back, preserving selected internal flags. Creation initializes link count, uid/gid/project ownership, timestamps, fork format, inherited flags, optional attr fork setup, and logs the inode. Unlinked-list insertion reads the AGI, validates the target bucket, updates in-core back references or reloads missing inodes, logs inode next pointers, and changes the bucket head. Removal updates the inode, next inode backref, previous inode or bucket head, and clears in-core links. Link helpers adjust timestamps, pin overflow/underflow counts, log core fields, and add zero-link inodes to the unlinked list.

## Dependencies
The file depends on VFS inode ownership helpers, XFS transaction logging, inode fork initialization, AGI access, inode allocation/freeing, health marking, bmap validation for inherited hints, tracepoints, and unlink log item helpers.

## Integration Points
`xfs_inode_init` is used by inode creation paths after allocation. Directory unlink, rename, O_TMPFILE, and inactive/free paths rely on `xfs_iunlink` and `xfs_iunlink_remove`. The unlinked-list logic coordinates on-disk AGI buckets with in-core inode cache lookups. Flag conversion feeds ioctl-facing inode flag reporting and updates.

## Risks
The in-core double-linked unlinked list is protected by AGI buffer locking assumptions; lock ordering or cache lookup mistakes can corrupt zero-link inode recovery. Inherited extent hints are sanitized to avoid propagating invalid realtime alignment. Link count pinning avoids overflow/underflow but can mask repeated caller bugs. Optional attr-fork creation is required for parent pointers, so missing it can create metadata inconsistency.

## Test and Build Signals
Build coverage requires inode allocation, transaction, AGI, and unlink item helpers. Runtime signals include creating files with inherited flags, unlinking and freeing zero-link inodes, O_TMPFILE creation, link count overflow/underflow warnings, and recovery or scrub checks of AGI unlinked buckets.
