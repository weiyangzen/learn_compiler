# Research: sources/linux/fs/xfs/scrub/bmap.c

## Purpose
This file scrubs inode block mappings for data, attr, and CoW forks. It validates fork formats, bmbt records, incore extent mappings, realtime mappings, reverse mappings, and ownership/refcount relationships.

## Important APIs and Data Structures
- `xchk_setup_inode_bmap` obtains and locks the inode, drains intent work, flushes dirty data, waits for DIO, and prepares a transaction.
- `struct xchk_bmap_info` tracks the scrub context, extent cursor, previous mapping, fork id, realtime/shared state, and whether the incore tree was preloaded.
- `xchk_bmap_data`, `xchk_bmap_attr`, and `xchk_bmap_cow` are public scrub entry points.
- Internal helpers validate bmbt records, incore extents, delalloc records, rmap xrefs, realtime xrefs, and reverse-rmap coverage for zapped forks.

## Control Flow
Setup locks regular-file IO paths, flushes or invalidates page cache when appropriate, allocates a scrub transaction, attaches quotas, and locks the inode. Scrub rejects impossible fork/feature combinations, checks btree format by walking bmbt blocks when present, loads the incore extent tree, iterates merged contiguous extents, validates ordering and file/physical ranges, handles delalloc separately, and cross-references datadev or realtime mappings. For suspicious empty data or attr forks, it scans all rmaps to ensure no reverse mappings are missing from the bmap.

## Dependencies
The file depends on inode fork APIs, bmap and bmbt helpers, rmap/rtrmap/refcount xrefs, realtime group helpers, page cache writeback, quota attach, scrub health tracking, and common AG/rtgroup cursor setup.

## Integration Points
Repair in `bmap_repair.c` rebuilds forks that this file marks corrupt. Attr content scrub in `attr.c` assumes attr fork mappings are coherent. AG-level xref helpers from allocation and refcount scrub validate mapped physical blocks.

## Risks
The scrubber must reconcile on-disk bmbt records with incore extent cache state while holding the right locks. Reflink data forks need range rmap lookups because physical extents can be shared. Delalloc extents exist only in memory and cannot be cross-referenced on disk. Empty zapped-fork detection is heuristic and intentionally scans rmaps only in narrow cases.

## Test and Build Signals
Runtime signals include corrupt fork format, bmbt owner mismatch, incore/on-disk extent mismatch, missing rmap, free-space overlap, inode-chunk overlap, shared/CoW staging conflicts, and zapped-fork health marks. Build coverage should include realtime, reflink, rmapbt, rtrmapbt, and large extent count paths.
