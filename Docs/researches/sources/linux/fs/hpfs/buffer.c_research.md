# Research: sources/linux/fs/hpfs/buffer.c

## Purpose
This file provides HPFS buffer-head mapping helpers, hotfix-sector remapping, read-ahead, and 4-sector dnode/bitmap buffer management.

## Important APIs and Data Structures
`hpfs_search_hotfix_map()` and `hpfs_search_hotfix_map_for_range()` translate bad sectors through the loaded hotfix map. `hpfs_prefetch_sectors()`, `hpfs_map_sector()`, and `hpfs_get_sector()` handle single-sector I/O. `hpfs_map_4sectors()`, `hpfs_get_4sectors()`, `hpfs_brelse4()`, and `hpfs_mark_4buffers_dirty()` manage 2048-byte structures that span four 512-byte sectors.

## Control Flow
Mapping functions assert the global HPFS lock, optionally prefetch sectors, remap hotfixed sector numbers, and return buffer data. Four-sector mapping reads or gets all four sectors and returns a contiguous pointer when the buffer cache provides contiguous memory, otherwise it allocates a 2 KiB bounce buffer. Dirtying copies bounce-buffer data back into the four buffer heads before marking them dirty.

## Dependencies
The file depends on buffer-head APIs, block read-ahead helpers, the HPFS hotfix arrays in `hpfs_sb_info`, and the global filesystem lock contract from `hpfs_fn.h`.

## Integration Points
Allocation bitmaps, dnodes, fnodes, anodes, code pages, and EA storage all use these mapping helpers. Higher-level code relies on hotfix handling here rather than duplicating remap logic.

## Risks
Four-sector users must always call `hpfs_brelse4()` and must call `hpfs_mark_4buffers_dirty()` before release after modifications. Hotfixes interrupt contiguous runs, so file mapping must limit extents through `hpfs_search_hotfix_map_for_range()`. Calling these helpers without the HPFS lock violates the asserted locking model.

## Test and Build Signals
Runtime signals include successful directory and bitmap access, correct behavior when four buffers are not physically contiguous in memory, hotfix remapping of bad sectors, and no buffer leaks under error paths.
