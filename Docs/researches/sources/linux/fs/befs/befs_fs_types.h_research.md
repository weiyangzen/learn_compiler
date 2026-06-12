# Research: sources/linux/fs/befs/befs_fs_types.h

## Purpose
This header defines BeFS on-disk data structures, constants, magic values, flags, and bitwise disk-endian integer types.

## Important APIs/Data Structures
Important definitions include name and symlink limits, `BEFS_NUM_DIRECT_BLOCKS`, superblock magic values, inode flags, `fs16`/`fs32`/`fs64`, `befs_disk_block_run`, `befs_block_run`, `befs_super_block`, `befs_disk_data_stream`, `befs_data_stream`, `befs_inode`, `befs_disk_btree_super`, and B+tree node header types.

## Control Flow
This header has no executable control flow. It provides packed disk layouts that implementation files read from block buffers and convert to CPU-native structures.

## Dependencies
It depends on Linux integer types under `__KERNEL__` and compiler support for packed attributes. Endian conversions are implemented separately in `endian.h`.

## Integration Points
`super.c` reads `befs_super_block`; `inode.c` validates `befs_inode`; `datastream.c` maps `befs_data_stream`; `btree.c` parses B+tree superblocks and node headers; `linuxvfs.c` uses limits and flags when building VFS inodes.

## Risks
Packed layout correctness is critical because these structures are cast over disk buffers. Any field-size mismatch or endian misuse can corrupt lookups and block mapping. The double-indirect run-length comment notes ambiguity about block versus 4K units, which affects large block-size volumes.

## Test/Build Signals
Build signals are clean sparse/bitwise use of `fs16`/`fs32`/`fs64`. Runtime signals include valid superblock magic detection, inode validation, directory B+tree traversal, and long symlink/datastream reads on both little- and big-endian BeFS images.
