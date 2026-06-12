# Research: sources/linux/fs/xfs/scrub/rmap.c

## Purpose
This file scrubs the per-AG reverse mapping btree. It validates rmap record structure, ordering, overlap rules, mergeability, AG metadata coverage, and consistency with allocation, inode, refcount, and CoW metadata.

## Important APIs/Data Structures
Key entry points are `xchk_setup_ag_rmapbt`, `xchk_rmapbt`, `xchk_xref_is_only_owned_by`, `xchk_xref_is_not_owned_by`, and `xchk_xref_has_no_owner`. `struct xchk_rmap` tracks previous and overlapping records plus bitmaps for AG metadata ownership classes: filesystem headers, log, AG metadata, inode btrees/chunks, and refcountbt blocks.

## Control Flow
Setup enables intent draining and optional repair preparation, then initializes AG btree scrub state. Before walking the rmapbt, `xchk_rmapbt_walk_ag_metadata` builds expected ownership bitmaps by walking AG headers, AGFL, allocation btrees, inode btrees, and refcountbt. `xchk_btree` then visits each rmap record. Each record is decoded, checked, scanned for stale unwritten flags in node keys, tested for mergeability and illegal overlap, cross-referenced with other metadata, and compared against expected metadata bitmaps. After the walk, any remaining set bits indicate missing rmap records.

## Dependencies
The scrubber depends on rmap, allocation, inode allocation, refcount, AGFL, btree, and bitmap helpers. It can create temporary cursors when normal setup omitted a cursor due to poor metadata health.

## Integration Points
The exported xref helpers are used by other scrubbers to validate ownership constraints. `xchk_rmapbt` is the scrub operation for AG rmapbt and coordinates with refcount scrub for shared extent constraints.

## Risks
AG metadata bitmap comparison is only meaningful if the metadata walk completes. Overlap checks must distinguish reflink-shareable data fork mappings from metadata and unwritten mappings. Preen behavior for stale unwritten key flags intentionally reports optimization rather than corruption.

## Test/Build Signals
Signals include corrupt flags for malformed records, xref corrupt flags for metadata bitmap mismatches, and preen flags for unwritten bits in rmap node keys. Tests should exercise reflink and non-reflink configurations.
