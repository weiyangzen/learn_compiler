# Research: sources/linux/fs/xfs/scrub/rtrmap.c

## Purpose
This file scrubs realtime reverse mapping btrees. It validates rtrmap record structure, mergeability, overlap rules, and consistency with realtime bitmap and realtime refcount metadata.

## Important APIs/Data Structures
Entry points are `xchk_setup_rtrmapbt`, `xchk_rtrmapbt`, `xchk_xref_has_no_rt_owner`, `xchk_xref_has_rt_owner`, and `xchk_xref_is_only_rt_owned_by`. `struct xchk_rtrmap` tracks the previous rmap and the furthest-reaching overlapping record.

## Control Flow
Setup handles draining, optional repair setup, rtgroup initialization, realtime scrub setup, live rmap inode installation, and full rtgroup locking. Scrub repairs/checks metadata inode forks first, builds owner information for the rtrmap btree inode, and walks the btree. Each record is decoded and checked with realtime rmap validation, then tested for mergeability and illegal overlap. Cross-reference checks ensure mapped blocks are used in the rtbitmap and that shared regions agree with rtrefcount rules.

## Dependencies
The file depends on realtime group metadata, rtrmap btree helpers, metadata inode scrub, realtime bitmap xrefs, realtime refcount xrefs, and generic scrub btree walking.

## Integration Points
The exported xref helpers are used by rtbitmap, rgsuper, rtrefcount, and other realtime scrubbers to assert ownership properties. Repair setup is delegated to `xrep_setup_rtrmapbt`.

## Risks
Overlap is legal only for shareable realtime data mappings when realtime reflink is enabled. The file currently has a sensitive branch where CoW staging xref calls must use the realtime refcount helper semantics; wrong helper selection would misdirect corruption reporting.

## Test/Build Signals
Signals include btree corruption for malformed, mergeable, or illegally overlapping records and xref corruption for bitmap/refcount disagreement. Tests should cover realtime reflink enabled and disabled.
