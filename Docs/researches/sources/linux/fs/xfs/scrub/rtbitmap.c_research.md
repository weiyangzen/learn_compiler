# Research: sources/linux/fs/xfs/scrub/rtbitmap.c

## Purpose
This file scrubs realtime bitmap metadata for a realtime group. It checks superblock-derived realtime geometry, validates the bitmap inode and file mappings, walks free extents from the rtbitmap, and cross-references free and used regions against realtime rmap and refcount metadata.

## Important APIs/Data Structures
Entry points are `xchk_setup_rtbitmap`, `xchk_rtbitmap`, and `xchk_xref_is_used_rt_space`. The scrub context buffer is `struct xchk_rtbitmap`, defined in `rtbitmap.h`, which stores geometry, reservations, scratch word storage, and progress fields such as `next_free_rgbno`.

## Control Flow
Setup allocates the flexible bitmap context, initializes the rtgroup, optionally prepares repair, allocates a transaction, installs the live rtbitmap inode, attaches quotas, locks realtime metadata, and computes stable geometry. Scrub compares computed geometry against superblock fields, validates bitmap inode size and fork metadata, confirms every file block is mapped with written extents, and walks all free extents through `xfs_rtalloc_query_all`. Each free record is validated, cross-referenced as unowned and unshared, and gaps between free records are checked as owned. The final tail of the rtgroup is checked as owned.

## Dependencies
The file depends on realtime allocation, rtgroup locking, bmap, inode, rmap, refcount xref helpers, and repair setup declarations. Zoned filesystems take a separate validity path in `xchk_xref_is_used_rt_space`.

## Integration Points
Other realtime scrubbers call `xchk_xref_is_used_rt_space` to verify that an extent is not free. Repair setup hooks into `xrep_setup_rtbitmap` when repair is possible.

## Risks
Geometry is only safe to compute after locking against growfsrt. A corrupt rtbitmap can cascade into xref failures in summary and rmap checks. Free-space records must be converted carefully between rt extents, rt blocks, and rtgroup blocks.

## Test/Build Signals
Signals include inode corruption flags for bad geometry or file size, file-block corruption for bad mappings, and xref corruption for mismatched rmap/refcount state. Tests should include nonempty tails and zoned rt configurations.
