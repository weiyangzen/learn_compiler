# Research: sources/linux/fs/hfsplus/wrapper.c

## Purpose
This file locates and validates an HFS+ volume header, including HFS wrapper and partition/session handling, and sets the superblock's basic block geometry. It also provides `hfsplus_submit_bio()` as the low-level sector I/O helper used while mounting and updating volume headers.

## Important APIs and Data Structures
`struct hfsplus_wd` captures embedded-volume placement from an HFS wrapper MDB. `hfsplus_submit_bio()` aligns HFS+ 512-byte sector addresses to the device logical I/O size and calls `bdev_rw_virt()`. `hfsplus_read_wrapper()` fills `HFSPLUS_SB(sb)` fields such as `s_vhdr`, `s_backup_vhdr`, `alloc_blksz`, `blockoffset`, `part_start`, `sect_count`, and `fs_shift`.

## Control Flow
Mount setup starts by setting a minimum block size and finding the active CD-ROM session if applicable. It reads the primary volume header, accepts HFS+ and HFSX signatures, follows HFS wrapper metadata when the wrapper signature is found, or asks the partition scanner to locate a candidate partition. After a valid header is found, it reads the backup header, checks matching signatures, validates the allocation block size, chooses a block size aligned to the partition start, and records block-offset geometry.

## Dependencies
The file depends on block-device helpers, CD-ROM multisession/TOC APIs, unaligned big-endian accessors, HFS+ raw on-disk offsets, `hfs_part_find()`, and the HFS+ superblock-private state in `hfsplus_fs.h`.

## Integration Points
`hfsplus_read_wrapper()` is part of superblock mount initialization before catalog, extents, and allocation structures can be interpreted. `hfsplus_submit_bio()` is shared by header and wrapper code that needs direct block-device I/O at HFS+ sector granularity.

## Risks
Wrapper and partition discovery can loop through rereads, so invalid media must fail cleanly through the error exits. The I/O helper rounds unaligned sectors down to logical block boundaries, so write callers must preserve the surrounding data in the buffer. Incorrect block-size selection would corrupt all later sector-to-block translations.

## Test and Build Signals
Build coverage requires HFS+ plus block-device and CD-ROM APIs. Runtime signals include mounting bare HFS+, HFSX, wrapped HFS+, and partitioned images, rejecting mismatched backup headers, and correctly mounting multisession optical images when a session is specified or detected.
