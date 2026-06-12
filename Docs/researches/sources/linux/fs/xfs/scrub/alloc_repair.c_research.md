# Research: sources/linux/fs/xfs/scrub/alloc_repair.c

## Purpose
This file repairs the AG free-space btrees by deriving free extents from reverse mappings, then rebuilding both bnobt and cntbt together. It also revalidates both trees after repair.

## Important APIs and Data Structures
- `xrep_setup_ag_allocbt` flushes busy extents before scrub/repair can reuse free-space information.
- `struct xrep_abt` owns bitmaps for old allocation btree blocks, staging state for new bnobt/cntbt, an `xfarray` of free records, counters, and scan position.
- `xrep_allocbt` is the main repair entry point and sets both BNOBT and CNTBT sick masks.
- `xrep_revalidate_allocbt` reruns both scrubbers after rebuild.

## Control Flow
Repair requires rmapbt and an empty busy-extent list. It allocates storage for worst-case fragmented free space, scans rmapbt records to find gaps, records OWN_AG blocks, tracks rmapbt and AGFL blocks that must not be reaped, and subtracts those from old allocation-btree candidates. It sorts free records by length, reserves blocks for new btrees from the observed free space, bulk-loads cntbt and then bnobt, commits staged roots into AGF, resets AGF counters and per-AG state, rolls the transaction, and reaps old btree blocks.

## Dependencies
The algorithm depends on complete rmapbt coverage, AGFL walking, inode allocation checks, refcount checks, `xagb_bitmap`, `xfarray`, staged btree bulk loading, newbt reservation helpers, and reap helpers. It also uses deferred rmap/free operations when disposing reserved-but-unused blocks.

## Integration Points
`alloc.c` setup calls `xrep_setup_ag_allocbt` before repair-capable scrub. AGF state is updated through AGF buffer logging and `xrep_reinit_pagf`. Old blocks are reaped through repair common code after new roots are live.

## Risks
The repair cannot run without rmapbt. If rmap records are incomplete or crosslinked, derived free-space records can be wrong and are rejected through inode/refcount/free checks. Reserving btree blocks from the same free list changes record ordering and requires careful resorting. Old btree block reaping races are mitigated by per-AG alternate height fields.

## Test and Build Signals
Important signals include successful compilation with online repair, rmapbt, reflink/refcount, and btree staging. Runtime tests should cover fragmented AGs, reflink overlap, AGFL-owned OWN_AG blocks, busy extent flushing, and post-repair `xrep_revalidate_allocbt`.
