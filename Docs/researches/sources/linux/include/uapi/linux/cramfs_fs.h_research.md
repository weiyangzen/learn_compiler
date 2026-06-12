# Research: sources/linux/include/uapi/linux/cramfs_fs.h

## Purpose
This header defines the on-disk cramfs filesystem format exposed to userspace tools, including inode bitfields, superblock layout, feature flags, and block-pointer flags.

## Important APIs/Data Structures
Core structures are `struct cramfs_inode`, `struct cramfs_info`, and `struct cramfs_super`. Important constants include bitfield widths, `CRAMFS_MAXPATHLEN`, `CRAMFS_SIGNATURE`, feature flags such as `CRAMFS_FLAG_HOLES` and `CRAMFS_FLAG_EXT_BLOCK_POINTERS`, `CRAMFS_SUPPORTED_FLAGS`, and block flags `CRAMFS_BLK_FLAG_UNCOMPRESSED` and `CRAMFS_BLK_FLAG_DIRECT_PTR`.

## Control Flow
There is no executable flow. Filesystem builders and readers populate or parse the superblock, root inode, directory inode records, and compressed block-pointer tables according to the declared bit widths and flags.

## Dependencies
The header depends on Linux fixed-width types and filesystem magic constants.

## Integration Points
It integrates the cramfs kernel filesystem, mkcramfs-like tooling, image validators, and boot/runtime code that consumes compressed read-only images.

## Risks
C bitfield layout and on-disk compatibility are central risks. Path length is derived from a 6-bit namelen field. Unsupported feature flags must cause rejection, and block pointer flag bits share space with offsets.

## Test/Build Signals
Build signals are image tools and filesystem code compiling against the layout. Test signals include mounting known cramfs images, warning on out-of-range bitfield values, and decoding holes, shifted roots, external block pointers, and direct blocks correctly.
