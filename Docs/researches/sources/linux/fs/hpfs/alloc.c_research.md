# Research: sources/linux/fs/hpfs/alloc.c

## Purpose
This file manages HPFS free-space bitmaps, directory-band allocation, sector allocation/freeing, dnode/fnode/anode allocation, and discard trimming.

## Important APIs and Data Structures
Key public functions include `hpfs_chk_sectors()`, `hpfs_alloc_sector()`, `hpfs_alloc_if_possible()`, `hpfs_free_sectors()`, `hpfs_check_free_dnodes()`, `hpfs_free_dnode()`, `hpfs_alloc_dnode()`, `hpfs_alloc_fnode()`, `hpfs_alloc_anode()`, and `hpfs_trim_fs()`. It uses main bitmaps, the dnode bitmap, `struct quad_buffer_head`, and counters in `struct hpfs_sb_info`.

## Control Flow
Allocation first searches near a requested sector, then around the current bitmap and all bitmaps, reducing forward preallocation if needed. Directory dnodes prefer the directory band when enough free dnodes remain, otherwise they fall back to normal sectors. Freeing marks bits available and updates cached free counters. Object allocators reserve sectors, map fresh buffers, initialize HPFS magic and tree headers, and roll back on mapping failure. Trim scans free bitmap runs and issues discard requests under the HPFS lock.

## Dependencies
The file depends on bitmap mapping helpers from `map.c`, 4-sector buffer helpers from `buffer.c`, HPFS superblock state, `hpfs_error()`, `hpfs_get_free_dnodes()`, and block discard support.

## Integration Points
Anode, dnode, namei, and EA code call these allocation helpers when extending files, directories, or metadata. File truncation and deletion paths return sectors through the same bitmap routines.

## Risks
Bitmap bit polarity is critical: allocated sectors are cleared and free sectors are set. Dnodes must be 4-sector aligned. Directory mutations preflight free dnodes because running out mid-split can corrupt a directory tree. Cached free counters are invalidated on underflow/overflow.

## Test and Build Signals
Runtime signals include creating files/directories until ENOSPC, deleting them and recovering free space, trimming free ranges, strict-check mode detecting bad sector ownership, and directory-band allocation/free counters staying consistent.
