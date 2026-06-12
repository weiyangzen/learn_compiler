# Research: sources/linux/fs/ext4/fsmap.c

## Purpose
`fsmap.c` implements ext4's filesystem reverse-map style reporting for `FS_IOC_GETFSMAP`. It reports physical block ranges on the data device and optional external journal device, including free space, unknown gaps, fixed metadata, inode tables, bitmaps, group descriptors, superblocks, and journal extents.

## Important APIs and Data Structures
The public functions are `ext4_fsmap_from_internal()`, `ext4_fsmap_to_internal()`, and `ext4_getfsmap()`. The conversion helpers translate between block-unit `struct ext4_fsmap` and byte-unit generic `struct fsmap`.

`struct ext4_getfsmap_info` carries query state: output head, formatter callback, next expected filesystem block, active device, active block group, low/high keys, retained trailing free extent, fixed metadata list, and last-record flag. `struct ext4_getfsmap_dev` pairs encoded device ids with data-device or log-device handlers.

Key helpers include `ext4_getfsmap_helper()` for gap detection and output formatting, `ext4_getfsmap_datadev_helper()` for free-space records from mballoc, `ext4_getfsmap_meta_helper()` for metadata records, `ext4_getfsmap_logdev()` for external journal reporting, `ext4_getfsmap_find_fixed_metadata()` for collecting fixed metadata, and `ext4_getfsmap_datadev()` for block-group iteration.

## Control Flow
`ext4_getfsmap()` validates flags and devices, initializes handlers for the filesystem device and optional journal device, sorts them by device id, constructs per-device low/high keys, and invokes each relevant handler. It supports continuation by advancing a nonzero-length low key past the previous record.

The data-device handler clamps the query to filesystem bounds, converts filesystem-wide block keys to block-group-relative cluster keys, builds a sorted and merged list of fixed metadata, and queries free extents through `ext4_mballoc_query_range()`. Free-space callbacks merge adjacent free extents across block-group boundaries when possible and interleave fixed metadata records from the metadata list. `ext4_getfsmap_helper()` emits unknown gaps whenever the next record starts after `gfi_next_fsblk`, supports count-only mode, and aborts when the caller-provided record count is full.

The log-device handler fabricates a single mapping for the external journal using `journal->j_blk_offset` and `journal->j_total_len`.

## Dependencies
This file depends on ext4 superblock, group descriptor, block-group, and cluster conversion helpers; mballoc range-query callbacks; Linux list sorting; generic fsmap constants; encoded block device ids; and ext4 tracepoints. It uses `GFP_NOFS` allocations for metadata records to avoid filesystem reclaim recursion.

## Integration Points
The ioctl layer calls `ext4_getfsmap()` with a formatter that copies records to userspace. `mballoc.c` supplies free-space enumeration, while ext4 group metadata helpers provide bitmap, inode-table, superblock, and descriptor locations. External journal support integrates with `s_journal_bdev_file`.

## Risks
Unit conversion is a recurring risk: public fsmap uses bytes, this implementation mostly uses filesystem blocks, and mballoc callbacks use clusters within block groups. Off-by-one errors in low/high keys or continuation handling can duplicate, skip, or overrun records.

The metadata list is dynamically allocated and must be freed on every error path. The code interleaves free-space and fixed metadata records; incorrect ordering can cause false unknown gaps or wrong owner attribution. Count-only mode must match normal output cardinality, including gap records and final dummy handling.

## Test and Build Signals
Build coverage requires `fsmap.h`, `mballoc.h`, and tracepoint compatibility. Runtime tests should issue `FS_IOC_GETFSMAP` over full and partial ranges, with zero count for counting, with small counts to force continuation, across block-group boundaries, and on filesystems with an external journal. Results should show fixed metadata owners, free-space records, unknown gaps where applicable, and `FMH_OF_DEV_T` output flags.
