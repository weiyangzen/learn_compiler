# Research: sources/linux/fs/jfs/jfs_incore.h

## Purpose

`jfs_incore.h` defines JFS-private in-memory state attached to Linux VFS inodes and superblocks. It also provides helper macros for locks, commit flags, and conversion between generic VFS objects and JFS-private structures.

## Important APIs/data structures

- `struct jfs_inode_info` embeds JFS inode metadata: fileset, mode flags, saved uid/gid, inode extent descriptor, ACL/EA descriptors, creation time, directory index counter, lock state, allocation group tracking, commit flags, inline roots/data, quota pointers, device number, and the embedded `struct inode`.
- The union inside `jfs_inode_info` overlays file xtree root/imap pointer, directory table/dtree root, and inline symlink/EA storage.
- Lock helpers: `IREAD_LOCK`, `IREAD_UNLOCK`, `IWRITE_LOCK`, `IWRITE_UNLOCK`.
- Commit flags include `COMMIT_Nolink`, `COMMIT_Inlineea`, `COMMIT_Freewmap`, `COMMIT_Dirty`, `COMMIT_Dirtable`, `COMMIT_Stale`, and `COMMIT_Synclist`.
- `struct jfs_sb_info` stores mount-wide state: block/log/map inodes, journal, block size geometry, aggregate IDs, UUIDs, commit state, generation counters, bmap descriptor, NLS table, mount options, and trim settings.
- Helpers: `JFS_IP`, `JFS_SBI`, `jfs_dirtable_inline`, and `isReadOnly`.

## Control flow

This header has no standalone runtime flow, but its helpers drive many control decisions. Code uses `JFS_IP`/`JFS_SBI` to reach private state, lock macros to serialize xtree/imap/special-inode access, commit flags to decide what must be written to disk, and `isReadOnly` to reject metadata updates when no journal is attached.

## Dependencies

It includes Linux locking/slab/bitops/UUID headers and JFS type, xtree, and dtree headers. Consumers rely on it as the central bridge between Linux VFS structures and JFS internals.

## Integration points

- `jfs_imap.c` copies fields between `jfs_inode_info` and disk dinodes.
- `jfs_dtree.c` stores directory roots and index tables in the directory overlay.
- `jfs_extent.c` uses `ixpxd`, allocation-group state, and commit mutexes.
- Superblock setup and mount code populate `jfs_sb_info`, which almost every JFS subsystem reads.

## Risks

- The union overlays several on-disk root/inline areas; incorrect mode assumptions can overwrite unrelated metadata.
- Commit flags coordinate with transaction code, so clearing a flag too early can lose metadata updates.
- Lock subclass enums encode lockdep ordering; misuse can hide or introduce deadlocks.
- `isReadOnly` treats absence of a log as read-only, which is subtle but important for no-write checks.

## Test/build signals

- Build signal: all JFS compilation units must agree on `struct jfs_inode_info` and `struct jfs_sb_info` layout.
- Runtime signal: mount option handling, inode read/write, directory indexing, inline symlink/EA behavior, and read-only/no-journal update rejection.
- Locking signal: lockdep coverage for imap, dmap, and normal inode lock nesting.
