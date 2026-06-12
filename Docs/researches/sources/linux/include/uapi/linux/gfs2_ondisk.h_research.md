# Research: sources/linux/include/uapi/linux/gfs2_ondisk.h

## Purpose
This header defines the on-disk format for the GFS2 clustered filesystem. It documents magic values, format numbers, metadata types, block-state encodings, inode flags, directory and extended-attribute records, journal records, quota records, and statfs/quota change structures.

## Important APIs and Data Structures
Key records include `struct gfs2_meta_header`, `gfs2_sb`, `gfs2_rindex`, `gfs2_rgrp`, `gfs2_dinode`, `gfs2_dirent`, `gfs2_leaf`, `gfs2_ea_header`, `gfs2_log_header`, `gfs2_log_descriptor`, `gfs2_inum_range`, `gfs2_statfs_change`, and quota structures. Constants such as `GFS2_MAGIC`, `GFS2_BASIC_BLOCK`, `GFS2_FORMAT_*`, `GFS2_METATYPE_*`, `GFS2_DIF_*`, and log descriptor IDs define persistent compatibility.

## Control Flow
There is no executable flow. Filesystem code and tools parse disk blocks by first validating the magic/format and metadata header, then interpreting the block as a superblock, resource group, dinode, directory leaf, extended attribute block, log header, log descriptor, or quota/statfs record according to the metatype.

## Dependencies
It includes `<linux/types.h>` for fixed-width storage types and uses standard mode-bit conversion macros in directory-entry helpers.

## Integration Points
The header is shared by the kernel GFS2 implementation and user-space filesystem tools that inspect, create, repair, or recover GFS2 volumes. It is also a contract for journal recovery and clustered lock value blocks.

## Risks
On-disk structs are persistent ABI. Endianness, padding, size, and field-order mistakes can corrupt filesystems or make volumes unreadable. Feature or format changes must preserve old-volume compatibility.

## Test and Build Signals
Build signals include kernel and utility compilation against this header. Runtime signals include mounting valid GFS2 volumes, fsck/tool parsing of superblocks and resource groups, journal replay using log headers/descriptors, and correct quota/statfs accounting.
