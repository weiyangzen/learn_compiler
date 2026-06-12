# Research: sources/linux/fs/xfs/scrub/rtrmap_repair.c

## Purpose
This file rebuilds a realtime reverse mapping btree. It scans realtime file data fork mappings and CoW staging extents, maintains a live-updated in-memory rtrmap btree, bulk-loads a replacement metadata-inode btree, and reaps old rtrmapbt blocks.

## Important APIs/Data Structures
Entry points are `xrep_setup_rtrmapbt` and `xrep_rtrmapbt`. `struct xrep_rtrmap` owns new btree staging state, a mutex, in-memory `xfbtree`, old btree block bitmap, live rmap hook, inode scan cursor, memory cursor, and record count. `struct xrep_rtrmap_ifork` accumulates adjacent realtime data fork mappings into rmap records.

## Control Flow
Setup enables rmap gates, prepares xfbtree storage, and saves repair context in `sc->buf`. Repair fixes metadata inode forks, initializes scan state, records the realtime superblock owner for group zero, records CoW staging extents from rtrefcount, drops rtgroup locks and transaction resources, scans all inodes for realtime data fork mappings, then relocks realtime metadata. It scans AG rmapbts to find old rtrmapbt blocks, validates/counts memory-tree records, reserves and allocates blocks for a new metadata-inode btree, bulk-loads records from the memory tree, commits the staged rtrmap root to the inode, updates inode block counts, commits newbt state, and reaps old blocks.

## Dependencies
The repair depends on inode scanning, bmap walking, realtime rmap memory btrees, live rmap hooks, rtrefcount for CoW extents, AG rmap scans for old metadata-inode blocks, newbt inode staging, and metadir block reaping.

## Integration Points
This repair supplies the rtrmapbt that rtbitmap repair needs to reconstruct free space. It is called by realtime rmap scrub setup and the repair operation table.

## Risks
Dropping rtgroup locks during inode scan requires live-update hooks to prevent stale reconstruction. Only realtime data fork mappings are valid inputs; attr, bmbt, and non-realtime mappings are excluded or corrupt. Old btree block discovery depends on AG rmap correctness.

## Test/Build Signals
Runtime signals include aborted iscan state, record-count validation failures, reservation errors, and successful metadir block reaping. Tests should include live mapping updates during scan and rtgroup zero superblock ownership.
