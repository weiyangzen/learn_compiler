# Research: sources/linux/fs/xfs/scrub/ialloc_repair.c

## Purpose
`ialloc_repair.c` rebuilds both inode allocation btrees from reverse mapping information. It reconstructs inobt records from inode cluster blocks, bulk-loads new inobt/finobt trees, installs them into the AGI, resets AGI counters, and reaps old btree blocks.

## Important APIs/Data Structures
`struct xrep_ibt` contains the in-progress inode record, staging state for new inobt and finobt (`struct xrep_newbt`), a bitmap of old inode btree blocks, an xfarray of reconstructed records, counters, and cursor state. Public entry points are `xrep_iallocbt` and `xrep_revalidate_iallocbt`.

## Control Flow
Repair requires rmapbt. It scans all AG rmaps, recording old `OWN_INOBT` blocks and processing `OWN_INODES` extents cluster by cluster. Each cluster is read directly, free bits are inferred from cached or ondisk inode mode, and records are appended in order. New btrees are staged with fake roots, geometry is computed, blocks are reserved, records are bulk-loaded, staged roots are committed, AGI counters are reset, unused reservations are committed, and old tree blocks are reaped.

## Dependencies
This file depends on rmapbt, allocation btrees, inode cluster buffers, xfarray, AG block bitmaps, btree staging/bulk-load APIs, `newbt`, and reap helpers.

## Integration Points
It repairs both `XFS_SICK_AG_INOBT` and `XFS_SICK_AG_FINOBT` together. Revalidation temporarily switches scrub types so inobt and finobt cross-checks run in the right direction.

## Risks
Repair cannot run without rmapbt. Bad inode extents, invalid alignment, free-space overlap, or unreadable inode clusters abort repair. Once new roots are committed, cleanup must correctly free unused reservations and old btree blocks.

## Test/Build Signals
Tests should rebuild corrupt inobt, finobt, or both; cover sparse/non-sparse geometries; verify AGI counts; check old btree block reaping; and run `xrep_revalidate_iallocbt` after repair.
