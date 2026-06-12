# Research: sources/linux/fs/xfs/scrub/rtrefcount_repair.c

## Purpose
This file rebuilds a realtime refcount btree from realtime reverse mappings. It reconstructs shared and CoW staging records, stages a new metadata-inode btree, commits it to the rtrefcount inode, and reaps old btree blocks.

## Important APIs/Data Structures
Entry points are `xrep_setup_rtrefcountbt` and `xrep_rtrefcountbt`. `struct xrep_rtrefc` stores collected refcount records, new btree staging data, old rtrefcountbt block bitmap, scrub context, array cursor, and block counts. The sweep uses `rcbag` and `xfarray`.

## Control Flow
Repair requires rtrmapbt support and first fixes metadata inode forks. It scans all AG rmapbts to find blocks owned by the old rtrefcount metadata inode, then scans the rtgroup rmapbt to collect CoW staging extents and shareable written data mappings. A sweep-line overlap algorithm emits shared records when owner depth changes above one. Records are sorted with shared records before CoW records and checked for overlap. The new btree is staged in the rtrefcount inode with `xrep_newbt_init_metadir_inode`, transaction reservation is increased, blocks are allocated, records are bulk-loaded, the staged root is committed, inode block count is reset, the transaction rolls, and old blocks are reaped from the metadir filesystem block bitmap.

## Dependencies
The repair depends on rtrmapbt, AG rmapbt scans, realtime bitmap validation through `xrep_require_rtext_inuse`, newbt inode staging, quota-overriding transaction reservation, and common metadata inode repair.

## Integration Points
Called by the rtrefcount repair operation after setup allocates xfbtree storage. The rebuilt tree is used by realtime rmap and bitmap scrub to validate sharing and CoW state.

## Risks
Free or misaligned realtime extents cannot be accepted as refcount records. The repair trusts rtrmap data, so rtrmap corruption blocks reconstruction. Old btree blocks live in metadata inode space and must be discovered through AG rmaps.

## Test/Build Signals
Expected failures include `-EOPNOTSUPP` without rtrmapbt, `-EFSCORRUPTED` for bad rt extents, and allocation/reservation errors. A successful repair should be followed by rtrefcount scrub.
