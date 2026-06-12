# Research: sources/linux/fs/xfs/scrub/refcount.c

## Purpose
This file scrubs the per-allocation-group XFS reference count btree. It validates refcount records for shared and CoW staging extents, cross-references them against reverse mappings, and exposes helper xref routines used by other scrubbers to ask whether an AG extent is shared, CoW staging, or not.

## Important APIs/Data Structures
Key entry points are `xchk_setup_ag_refcountbt`, `xchk_refcountbt`, `xchk_xref_is_cow_staging`, `xchk_xref_is_not_shared`, and `xchk_xref_is_not_cow_staging`. The local `xchk_refcnt_check` tracks the refcount record being verified, the number of complete rmap owners already seen, and a list of partial rmap fragments. `xchk_refcbt_records` tracks previous records, expected unshared gaps, CoW block totals, and domain ordering while walking the btree.

## Control Flow
Setup optionally enables intent draining and prepares repair state before calling generic AG btree setup. Scrub walks the refcount btree via `xchk_btree` and `xchk_refcountbt_rec`. Each record is converted to an incore refcount record, checked structurally, checked for domain order and mergeability, cross-referenced with allocation and inode metadata, and then verified against overlapping rmap records. Fragmented rmap coverage is processed with a working-list algorithm that confirms the observed owner count matches the stored refcount. Gaps between shared refcount records are scanned in the rmapbt to ensure there are no hidden overlaps.

## Dependencies
The file depends on XFS btree, rmap, refcount, AG, transaction, and scrub common helpers. Cross-reference quality depends on valid `sc->sa.rmap_cur`, `sc->sa.refc_cur`, allocation btree, and inode btree cursors. Repair setup depends on `xrep_setup_ag_refcountbt` when online repair is available.

## Integration Points
`xchk_refcountbt` is the scrub operation for `REFCNTBT`. The exported xref helpers are called by rmap, allocation, inode, and other scrubbers. The scrubber contributes corruption, xcorrupt, and pre-repair decisions through `sc->sm->sm_flags`.

## Risks
The rmap-fragment algorithm assumes rmap query order by AG block and must release all temporary fragments on every path. Incorrect handling of CoW domain records can misclassify single-owner CoW staging. Skipped xrefs reduce confidence when supporting btrees are unhealthy.

## Test/Build Signals
Build requires reflink/refcount and rmap symbols from XFS. Runtime signals include `XFS_SCRUB_OFLAG_CORRUPT` for invalid records, xref corruption on mismatched rmap counts, and tracepoints such as `trace_xchk_refcount_incorrect`.
