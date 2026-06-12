# Research: sources/linux/fs/jfs/jfs_imap.h

## Purpose

`jfs_imap.h` defines the disk and in-core structures for the JFS inode allocation map and declares the inode-map manager interface.

## Important APIs/data structures

- Constants describe IAG layout: `EXTSPERIAG`, `SMAPSZ`, `EXTSPERSUM`, `PGSPERIEXT`, `MAXIAGS`, `MAXAG`, `AMAPSIZE`, and `SMAPSIZE`.
- Addressing macros: `INOTOIAG`, `IAGTOLBLK`, and `INOPBLK`.
- `struct iag` is the 4096-byte inode allocation group page, with AG start, free-list links, summary maps, working/persistent maps, and inode extent descriptors.
- `struct dinomap_disk` is the on-disk imap control page; `struct dinomap` is the host-endian in-core version.
- `struct inomap` wraps the in-core control data, imap inode pointer, free-list/AG locks, debug pointer, and atomic global counts.
- Public APIs cover mount/unmount/sync, inode allocation/free/read/write, persistent-map update, special inode handling, and filesystem extension.

## Control flow

This header supplies the state model used by `jfs_imap.c`: inode numbers map to an IAG, an IAG entry maps to an inode extent, and the extent maps to a dinode page. Allocation flows consult summary maps and AG control lists before updating working maps; commit flows update persistent maps.

## Dependencies

The header includes `jfs_txnmgr.h` and relies on geometry constants from `jfs_filsys.h`, extent descriptors (`pxd_t`), Linux `struct inode`, mutexes, and atomics through surrounding includes.

## Integration points

- Embedded in `jfs_inode_info` via `i_imap` for imap inodes.
- Used by mount code, inode creation/deletion paths, transaction commit, and extendfs.
- IAG extent descriptors interact with block-map allocation and metapage reads.

## Risks

- `struct iag` and `struct dinomap_disk` are exact on-disk layouts; field-size or endian mistakes are high impact.
- Atomic global counts and per-AG counts must agree with IAG page summaries.
- `INOPBLK` relies on filesystem page/block geometry; miscomputed `l2nbperpg` reads the wrong dinode.
- `MAXAG` and `MAXIAGS` bound allocator behavior and must match block-map assumptions.

## Test/build signals

- Build signal: users of imap APIs compile with consistent definitions of `struct tblock`, `struct inode`, and JFS geometry.
- Runtime signal: inode allocation and lookup across IAG boundaries, large inode counts, imap sync/unmount, and extendfs AG rebuild.
