# Research: sources/linux/fs/fat/fat.h

## Purpose
`fat.h` is the central private header for the FAT filesystem implementation. It defines mount options, in-memory superblock/inode state, FAT entry wrappers, attribute/mode helpers, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct fat_mount_options` stores parsed mount behavior: uid/gid, masks, NLS, timestamp, NFS, errors, VFAT options, discard, and compatibility flags.
- `struct msdos_sb_info` stores FAT geometry, locks, free-cluster state, NLS tables, inode hashes, FAT entry operations, and FSINFO state.
- `struct msdos_inode_info` embeds `struct inode` and tracks FAT-specific cluster starts, directory position, cache LRU, truncation lock, creation time, and metadata buffers.
- `struct fat_slot_info` describes located directory slots.
- Inline helpers include `MSDOS_SB()`, `MSDOS_I()`, `is_fat12/16/32()`, `fat_make_mode()`, `fat_make_attrs()`, `fat_checksum()`, cluster/block conversion, and FAT entry lifetime helpers.

## Control Flow
This header does not implement a standalone flow; it supplies the shared contracts used by the FAT core. The main paths are: mount setup fills `msdos_sb_info`; directory/inode code fills `msdos_inode_info`; FAT entry functions operate through `struct fat_entry`; namei code receives `fat_slot_info` from directory scanners.

## Dependencies
It includes kernel buffer-head, NLS, hash, ratelimit, msdos filesystem layout, fs context, and parser headers. The declared functions bind together `cache.c`, `dir.c`, `fatent.c`, `file.c`, `inode.c`, `misc.c`, and `nfs.c`.

## Integration Points
Every FAT source in this subset includes `fat.h`. It also exposes exported functions to the MS-DOS and VFAT front-end modules. The function declarations define boundaries for block mapping, directory operations, FAT entry access, inode lifecycle, mount parsing, timestamp conversion, sync helpers, and NFS export operations.

## Risks
Because this header owns shared layout and inline semantics, changes can affect mount parsing, inode writeback, NFS handles, and on-disk compatibility. Attribute conversion is especially subtle because read-only bits may live in mode bits or `i_attrs` depending on mount masks and directory `rodir` policy. FAT32 start-cluster encoding and endian conversion helpers are central to correctness.

## Test/Build Signals
`fat_test.c` directly tests `fat_checksum()` through this header. Broader build signals are strong because all FAT implementation files compile against these prototypes and inline helpers. ABI-like behavior is exercised by mounting FAT12/16/32, VFAT name creation, timestamp conversion, and NFS export modes.
