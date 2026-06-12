# Research: sources/linux/include/linux/f2fs_fs.h

## Purpose
Defines the F2FS on-disk format structures, constants, flags, and size calculations shared by the filesystem implementation and format-aware tools.

## Important APIs/Data Structures
Major constants describe block/sector sizes, active log counts, inode numbers, address sentinel values, quotas, names, devices, and checkpoint flags. Key structures include `f2fs_device`, `f2fs_super_block`, `f2fs_checkpoint`, `f2fs_orphan_block`, `f2fs_extent`, `node_footer`, `f2fs_inode`, `direct_node`, `indirect_node`, `f2fs_node`, NAT/SIT entries and blocks, summary/journal structures, `f2fs_dir_entry`, and `f2fs_dentry_block`. Macros calculate block conversions, inode address counts, SIT valid block/type fields, orphan block counts, and directory slots.

## Control Flow
Mount and recovery code reads the superblock at `F2FS_SUPER_OFFSET`, interprets checkpoint packs and flags, uses NAT/SIT metadata to map nodes and valid segments, replays orphan and summary data, and parses node/inode/direct/indirect structures to find data blocks and directory entries.

## Dependencies
Includes `linux/pagemap.h` and `linux/types.h`; relies on page-size-dependent block sizing and little-endian on-disk fields.

## Integration Points
Used by F2FS mount, checkpoint, recovery, node manager, segment manager, directory, compression, quota, encryption, and fsck/mkfs-compatible layout code.

## Risks
This is on-disk ABI: packing, endian types, flexible/zero-length placeholder layout, and page-size-dependent calculations must remain consistent. Comments warn summary and journal placeholder structures must be accessed through specific macros rather than `sizeof()`.

## Test/Build Signals
Signals include F2FS mount/fsck tests across block/page sizes, checkpoint recovery, NAT/SIT journal parsing, inline dentry/inode tests, compression metadata tests, endian/sparse checks, and image compatibility with existing tools.
