# Research: sources/linux/fs/ext4/bitmap.c

## Purpose
This file implements small bitmap helper routines for ext4, including counting free bits and verifying or setting inode and block bitmap checksums stored in group descriptors.

## Important APIs and Data Structures
- `ext4_count_free()` returns the number of clear bits in a bitmap byte range using `memweight()`.
- `ext4_inode_bitmap_csum_verify()` and `ext4_inode_bitmap_csum_set()` validate and update inode bitmap checksums.
- `ext4_block_bitmap_csum_verify()` and `ext4_block_bitmap_csum_set()` validate and update block bitmap checksums.
- Checksum fields are read from `struct ext4_group_desc` low and optional high halves depending on descriptor size.

## Control Flow
Checksum verification exits successfully when metadata checksums are disabled. When enabled, it computes a checksum over the relevant bitmap bytes using the superblock checksum seed, combines descriptor low/high checksum fields when available, masks to 16 bits for smaller descriptors, and compares. Setter functions compute the same checksum and write low/high fields.

## Dependencies
The file depends on `<linux/buffer_head.h>`, ext4 superblock/group descriptor definitions, feature checks, `ext4_chksum()`, and descriptor-size constants that indicate whether high checksum fields exist.

## Integration Points
`balloc.c` calls block bitmap checksum verification during bitmap validation. Inode allocation code uses inode bitmap checksum helpers. Descriptor updates elsewhere call the setter functions after modifying bitmaps.

## Risks
The checksum length must match the valid bitmap size: inode bitmaps use inodes per group, while block bitmaps use clusters per group. Descriptor-size handling must match on-disk format or high checksum halves may be ignored or misinterpreted.

## Test and Build Signals
Core ext4 build covers this file. Runtime signals include successful mount and allocation on filesystems with `metadata_csum`, detection of corrupted inode/block bitmaps, and clean checksum updates after inode or block allocation/free operations.
