# Research: sources/linux/fs/gfs2/meta_io.h

## Purpose
`meta_io.h` declares GFS2 metadata I/O helpers and small buffer manipulation utilities. It provides the shared interface for obtaining, reading, validating, wiping, and readahead-reading metadata buffers.

## Important APIs/Data Structures
- `gfs2_buffer_clear`, `gfs2_buffer_clear_tail`, `gfs2_buffer_copy_tail`: inline buffer-content helpers.
- `gfs2_meta_aops`, `gfs2_rgrp_aops`: metadata address-space operations exported by `meta_io.c`.
- `gfs2_mapping2sbd`: maps either a metadata glock address space or regular inode mapping back to `struct gfs2_sbd`.
- `gfs2_meta_new`, `gfs2_meta_read`, `gfs2_meta_wait`, `gfs2_getbuf`: core metadata buffer APIs.
- `REMOVE_JDATA` and `REMOVE_META`: tags for journal removal behavior.
- `gfs2_journal_wipe`, `gfs2_meta_buffer`, `gfs2_meta_inode_buffer`, `gfs2_meta_ra`: higher-level metadata APIs.
- `buffer_busy`: local macro checking dirty, locked, or pinned buffer state.

## Control Flow
Callers use `gfs2_getbuf`/`gfs2_meta_read` to obtain buffers and `gfs2_meta_wait` to wait for I/O. Metadata inode reads usually call `gfs2_meta_inode_buffer`, which wraps `gfs2_meta_buffer` with dinode type validation. Deallocation paths call `gfs2_journal_wipe` with `REMOVE_*` semantics to remove obsolete buffers from journal tracking.

## Dependencies
The header includes Linux buffer-head/string APIs and GFS2 in-core structures. `gfs2_mapping2sbd` depends on `gfs2_meta_aops` identity to detect metadata glock address spaces.

## Integration Points
- Used by log, log operations, recovery, quota, mount, inode, bmap, and resource-group code.
- `buffer_busy` is consumed by AIL/log paths to decide whether buffers can advance through AIL lists.
- `gfs2_mapping2sbd` lets log code recover the superblock from mappings during buffer removal and writeback.

## Risks
- `gfs2_buffer_copy_tail` assumes `from_head >= to_head`; callers violating this hit `BUG_ON`.
- `gfs2_mapping2sbd` depends on address-space operations pointer identity; new metadata address spaces must use the expected aops.
- `buffer_busy` treats pinned buffers as busy, which is essential for journal safety.

## Test/Build Signals
- Compile coverage should include every C file using metadata helper prototypes.
- Metadata validation failures should propagate as `-EIO` through `gfs2_meta_buffer`.
- Journal wipe and AIL tests should validate `REMOVE_JDATA` versus `REMOVE_META` handling.
