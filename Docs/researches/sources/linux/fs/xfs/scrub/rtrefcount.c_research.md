# Research: sources/linux/fs/xfs/scrub/rtrefcount.c

## Purpose
This file scrubs realtime refcount btrees. It mirrors AG refcount scrub logic for rtgroup block coordinates, enforcing realtime extent alignment and cross-referencing realtime rmap, bitmap, and metadata inode state.

## Important APIs/Data Structures
Entry points are `xchk_setup_rtrefcountbt`, `xchk_rtrefcountbt`, `xchk_xref_is_rt_cow_staging`, `xchk_xref_is_not_rt_shared`, and `xchk_xref_is_not_rt_cow_staging`. Local structures `xchk_rtrefcnt_check`, `xchk_rtrefcnt_frag`, and `xchk_rtrefcbt_records` track rmap coverage, partial fragments, previous records, gaps, CoW blocks, and domain ordering.

## Control Flow
Setup enables draining, optional repair setup, rtgroup initialization, realtime scrub setup, live inode installation, and full rtgroup locking. Scrub first validates the metadata inode forks, then walks the rtrefcount btree. Each record is structurally checked, verified to align to full realtime extents, checked for domain order and mergeability, cross-referenced as used rt space, and verified against rtrmap records with the fragment coverage algorithm. Gaps between shared records are checked for hidden overlapping rmaps, and final counters are compared with rmap-owned btree and CoW blocks.

## Dependencies
The file depends on realtime rmap cursors, AG rmap cursors for the metadata btree inode, realtime bitmap xref helpers, refcount btree helpers, and metadata inode fork scrub.

## Integration Points
Other realtime scrubbers call the exported xref helpers to ensure extents are not shared or CoW staging. Repair setup is delegated to `xrep_setup_rtrefcountbt`.

## Risks
Coordinate conversion between rt blocks and rtgroup blocks is delicate. Full realtime extent alignment is mandatory. Cross-referencing btree block counts requires both rtgroup rmap and AG rmap cursors; skipped xrefs reduce confidence.

## Test/Build Signals
Signals include btree corruption for malformed or misaligned records, xref corruption for count mismatches, and metadata inode fork corruption before btree traversal. Tests should cover shared, CoW, and gap cases.
