# Research: sources/linux/fs/ocfs2/localalloc.c

## Purpose
Implements OCFS2 per-node local allocation windows: sizing, load/shutdown, allocation decisions, bit reservation/claim/free, window sliding, throttling, and two-phase recovery of another node's local alloc file.

## Important APIs/data structures
- `ocfs2_la_default_mb()` and `ocfs2_la_set_sizes()` determine local alloc window size in clusters.
- `ocfs2_load_local_alloc()` reads and validates the slot's `LOCAL_ALLOC_SYSTEM_INODE`.
- `ocfs2_shutdown_local_alloc()` clears the local window and returns unused clusters to the global bitmap.
- `ocfs2_alloc_should_use_local()`, `ocfs2_reserve_local_alloc_bits()`, `ocfs2_claim_local_alloc_bits()`, and `ocfs2_free_local_alloc_bits()` implement the allocator-facing contract.
- `ocfs2_begin_local_alloc_recovery()` and `ocfs2_complete_local_alloc_recovery()` split recovery into journal-safe clearing and later global bitmap cleanup.
- Internal helpers operate on `struct ocfs2_local_alloc` embedded in a localalloc dinode and use `struct ocfs2_alloc_context` plus reservation maps.

## Control flow
Mount sizing computes a default bounded by group descriptor capacity, cluster size, block size, max slots, and localalloc bitmap capacity. Loading reads the localalloc inode for this slot, verifies flags and bitmap size, requires all counters and bits to be clean, stores the buffer in `osb->local_alloc_bh`, and enables local allocation.

An allocation first checks localalloc state and request size under `osb_lock`, then locks the localalloc inode. If the current window lacks free bits, it slides the window: reserves a new range from the global bitmap, starts a `OCFS2_WINDOW_MOVE_CREDITS` transaction, clears the old localalloc after copying it, returns old unused bits to the main bitmap, claims a new contiguous cluster range, resets the local bitmap and reservation map, and commits. Claiming a local allocation journals the localalloc dinode, reserves or scans clear bits, marks bits set, updates `i_used`, and dirties the buffer.

Recovery first copies and clears another slot's localalloc file before journal recovery is released. Completion later locks the global bitmap, starts a synchronous transaction, and frees any unused bits from the copied localalloc window back to the main bitmap.

## Dependencies
The file depends on OCFS2 allocation/suballocation, blockcheck, DLM glue, inode, journal, superblock, sysfile, tracepoints, buffer-head I/O, reservation maps, and global bitmap cluster release/claim helpers. It uses kernel bit operations, memory allocation, workqueues, and spinlocks.

## Integration points
General cluster allocation calls `ocfs2_alloc_should_use_local()` and localalloc reserve/claim/free helpers. Journal recovery in `journal.c` calls begin/complete localalloc recovery. Mount and unmount call load and shutdown. The delayed enable worker lets allocator pressure re-enable localalloc after ENOSPC or fragmentation throttling.

## Risks
The local window mirrors global bitmap ownership; clearing it before syncing a copy to the main bitmap is necessary to avoid double-free during failures. Window slide lock ordering is delicate, especially around truncate-log flush and global bitmap locks. Localalloc can be throttled or disabled when the global bitmap is fragmented or low on contiguous free space, so callers must handle `-ENOSPC` by falling back. Debug checks compare `i_used` with actual bitmap weight to catch localalloc corruption.

## Test/build signals
Build requires localalloc system inode layout, reservation maps, suballocator, and journal credit definitions. Runtime signals include mount refusing unrecovered localalloc state, successful small file allocations through localalloc, fallback on large allocations, window slides under pressure, clean shutdown returning unused bits, and node recovery reclaiming unused localalloc clusters without bitmap leaks.
