# Research: sources/linux/fs/xfs/scrub/bmap_repair.c

## Purpose
This file repairs inode data and attr fork block mappings by collecting reverse mappings for the inode, rebuilding the incore and on-disk bmap structures, and reaping old bmbt blocks.

## Important APIs and Data Structures
- `enum reflink_scan_state` tracks whether the repaired inode should keep or gain the reflink flag.
- `struct xrep_bmap` stores old bmbt block bitmap, newbt state, collected bmap records, block counters, fork id, reflink scan state, and unwritten-extent policy.
- `xrep_bmap`, `xrep_bmap_data`, and `xrep_bmap_attr` are the main repair entry points.
- `xrep_bmap_find_mappings`, `xrep_bmap_build_new_fork`, and `xrep_bmap_remove_old_tree` form the repair pipeline.

## Control Flow
Input checks require rmapbt, a supported fork format, and a valid inode file type for data fork repair. The repair scans realtime rmaps and all AG rmaps for records owned by the inode, validates that mapped blocks are not free or inode chunks, records old bmbt blocks separately, converts fork rmaps into bmap records, preserves delalloc records from the old incore tree, sorts records by file offset, and checks for overlap. It then stages a new fork using extents format when possible or a bulk-loaded bmbt when needed, installs the staged fork, updates inode block and quota counters, commits newbt reservations, rolls the transaction, and reaps old bmbt blocks.

## Dependencies
The algorithm depends on rmapbt/rtrmapbt, refcount btrees for reflink discovery, allocation and inode btrees for conflict checks, realtime group helpers, btree staging/newbt, `xfarray`, filesystem block bitmaps, quota accounting, and reap helpers.

## Integration Points
`bmap.c` detects corrupt fork mappings and the repair dispatcher calls these entry points. The rebuilt fork updates the inode directly through staged bmbt commit helpers and feeds old block ranges to scrub reap. Reflink discovery integrates with inode flag maintenance.

## Risks
Repair cannot reconstruct mappings without reverse mappings. Rmap records can be longer than bmbt record limits, so they must be split carefully. Realtime and datadev mappings have different validation rules. Delalloc preservation is limited to non-attr forks. Incorrect block count deltas would affect quota and inode accounting.

## Test and Build Signals
Important signals include repair of extent-format and btree-format forks, rmap-derived overlap rejection, old bmbt block reaping, delalloc preservation, reflink flag setting when shared extents are found, attr fork rejection of unwritten extents, and realtime mapping reconstruction.
