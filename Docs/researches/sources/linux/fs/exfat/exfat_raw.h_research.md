# Research: sources/linux/fs/exfat/exfat_raw.h

## Purpose

`exfat_raw.h` defines the on-disk exFAT format constants and packed structures consumed by the driver. It is the low-level schema for boot sectors and directory entries.

## Important APIs/data structures

- `struct boot_sector` models the 512-byte exFAT main/backup boot sector with packed fields for FAT/data offsets, cluster count, root cluster, volume flags, sector/cluster sizing, and signature.
- `struct exfat_dentry` is a packed tagged union for file, stream, filename, bitmap, upcase, volume-label, vendor, and generic secondary entries.
- Constants define signatures, cluster sentinel values (`EXFAT_EOF_CLUSTER`, `EXFAT_BAD_CLUSTER`, `EXFAT_FREE_CLUSTER`), allocation flags (`ALLOC_FAT_CHAIN`, `ALLOC_NO_FAT_CHAIN`), dentry type bytes, checksumming modes, file attributes, name lengths, sector-size limits, and timestamp bounds.

## Control flow

There is no executable flow. Runtime code reads raw sectors into these packed structures, classifies `type`, converts little-endian fields, and maps raw values into internal `TYPE_*`, `exfat_chain`, and inode state.

## Dependencies

The header depends only on `<linux/types.h>` for fixed-width and little-endian types. Implementation files pair it with `exfat_fs.h` for in-memory structures and helpers.

## Integration points

`balloc.c` reads bitmap dentries, `nls.c` reads upcase dentries, `dir.c` parses and writes all directory-entry variants, `inode.c` writes file/stream metadata, `namei.c` interprets file/stream entries, and superblock code outside this work item reads `struct boot_sector`.

## Risks

Packed layout and exact field sizes are non-negotiable; any drift corrupts on-disk parsing. Raw dentry type predicates are broad range checks, so code must further validate expected secondary-entry sequences. Timestamp and charset fields are limited by exFAT format constraints. Reserved clusters and sentinel values must never be treated as allocatable data clusters.

## Test/build signals

Build signals are mainly struct/constant references across exFAT files. Runtime format tests should mount images with valid boot sectors, bitmap/upcase/volume dentries, long names, empty files, no-FAT-chain files, and malformed raw type or cluster values.
