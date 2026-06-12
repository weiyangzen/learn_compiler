# Research: sources/linux/fs/xfs/scrub/alloc.c

## Purpose
This file scrubs XFS free-space btrees: the block-number ordered bnobt and the length-ordered cntbt. It validates each free-space record and cross-checks both trees against each other and against other ownership metadata.

## Important APIs and Data Structures
- `xchk_setup_ag_allocbt` prepares AG btree scrub, enables intent draining, and calls repair setup when repair is possible.
- `struct xchk_alloc` stores the previous allocation record to detect mergeable adjacent free extents.
- `xchk_allocbt` selects `sc->sa.bno_cur` or `sc->sa.cnt_cur` based on scrub type and invokes `xchk_btree`.
- `xchk_xref_is_used_space` is exported for other scrubbers to verify that a range is not represented as free space.

## Control Flow
Setup creates AG btree scrub context and optionally runs `xrep_setup_ag_allocbt`. Record scrub decodes an allocation btree record, validates it with `xfs_alloc_check_irec`, checks whether it could be merged with the previous record, and cross-references the opposite free-space tree. It then confirms the range is not an inode chunk, has no rmap owner, is not shared, and is not CoW staging. The exported used-space xref asks the bnobt whether any records intersect a range and flags corruption if they do.

## Dependencies
The file depends on XFS allocation btree APIs, rmap/refcount cross-reference helpers, inode allocation xrefs, and generic scrub btree walking infrastructure.

## Integration Points
AGF scrub uses allocation btree helpers to verify free-space counters. Bmap, AG header, and other metadata scrubbers call `xchk_xref_is_used_space` to ensure metadata or file mappings are not listed as free. Repair in `alloc_repair.c` rebuilds the same structures checked here.

## Risks
Cross-reference accuracy depends on both free-space cursors being available; a damaged opposite tree can cause incomplete xrefs. Mergeability checks assume record traversal order from the selected btree. Reflink and CoW checks are no-ops when the corresponding cursors are unavailable.

## Test and Build Signals
Runtime signals include bnobt/cntbt scrub results, tree-to-tree mismatch detection, mergeable record preconditions, and used-space cross-reference failures. Build coverage requires scrub btree and allocation btree support.
