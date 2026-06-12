# Research: sources/linux/fs/jfs/jfs_imap.c

## Purpose

`jfs_imap.c` manages the JFS disk inode allocation map. It mounts and syncs inode-map control pages, reads and writes disk inodes, allocates and frees inode numbers, grows inode allocation groups, updates persistent allocation maps during commit, and rebuilds inode-map AG lists after filesystem extension.

## Important APIs/data structures

- Public APIs: `diMount`, `diUnmount`, `diSync`, `diRead`, `diReadSpecial`, `diWriteSpecial`, `diFreeSpecial`, `diWrite`, `diFree`, `diAlloc`, `diUpdatePMap`, and `diExtendFS`.
- Core structures from `jfs_imap.h`: `struct inomap`, `struct dinomap`, `struct iag`, and per-AG `struct iagctl`.
- Private allocation helpers: `diAllocAG`, `diAllocAny`, `diAllocIno`, `diAllocExt`, `diAllocBit`, `diNewExt`, `diNewIAG`, `diIAGRead`, and `diFindFree`.
- Disk inode conversion helpers: `copy_from_dinode` and `copy_to_dinode`.

## Control flow

- `diMount` reads the imap control page into `struct inomap`, converts little-endian fields, initializes locks, and attaches it to the imap inode.
- `diUnmount` syncs unless mounted read-only or after mount error, invalidates imap pages, and frees the in-core map.
- `diRead` maps an inode number to IAG, inode extent, and dinode page, validates the dinode number/link count, then copies fields into the VFS/JFS inode.
- `diWrite` locates the dinode page, transaction-locks it through the imap inode, copies dirty xtree/dtree roots and inline data, updates base inode fields, and writes the metapage for commit.
- `diAlloc` chooses an allocation group based on directory/file policy, parent locality, and active growing files; it tries parent IAG, same AG, then other AGs.
- `diFree` clears working-map state, may free the backing inode extent, updates AG/IAG free lists, invalidates freed inode metapages, and commits a free-extent log record.
- `diNewIAG` either removes an IAG from the free-IAG list or extends the imap xtree with a new IAG page, initializes it, commits it, and duplicates the imap xtree into the secondary AIT when possible.
- `diUpdatePMap` changes the persistent map during transaction commit and links the IAG metapage into log sync state.
- `diExtendFS` rebuilds per-AG free-inode and free-extent lists after allocation group geometry changes.

## Dependencies

The implementation depends on JFS in-core inode/superblock state, filesystem geometry from `jfs_filsys.h`, on-disk dinode layouts, block-map allocation, xtree operations, transaction manager/log sync, metapage I/O, quota helpers, and Linux inode/page-cache primitives.

## Integration points

- `ialloc` in `jfs_inode.c` calls `diAlloc`; inode eviction/free paths call `diFree`.
- Generic inode read/write paths call `diRead` and `diWrite`.
- Mount code uses `diReadSpecial` for aggregate metadata inodes and `diMount` for imap setup.
- Transaction commit calls `diUpdatePMap` to reconcile working and persistent inode maps.
- Directory and file metadata roots copied here are produced by dtree/xtree code.

## Risks

- Lock ordering is central: AG lock, IAG metapage lock, imap read/write lock, free-IAG mutex, and commit mutex must stay consistent.
- IAG list updates intentionally pre-read multiple pages to avoid partial list corruption; missed rollback or release paths can corrupt free lists.
- Working map and persistent map have different lifetimes. Updating one without the other at the correct transaction phase risks leaked or double-allocated inodes.
- Special inode handling bypasses normal inode maps and depends on fixed aggregate offsets and secondary AIT health.
- `diNewIAG` has careful update and synchronous commit requirements; failures can desynchronize imap inode size, xtree, control page, and secondary copy.

## Test/build signals

- Build signal: prototypes must match `jfs_imap.h` and structure layout assumptions in `jfs_dinode.h`.
- Runtime signal: mount/unmount, inode allocation/free under concurrency, inode-map growth, special inode read/write, quota interaction, and filesystem extension.
- Recovery signal: crash tests around new IAG creation, inode extent free, persistent-map updates, and secondary AIT failure marking.
