# Research: sources/linux/fs/xfs/scrub/cow_repair.c

## Purpose
`cow_repair.c` repairs an inode's in-core CoW fork mappings when unwritten CoW staging extents are cross-linked, shared, or missing required refcount/rmap metadata. It replaces only repairable unwritten staging mappings with fresh CoW extents and reaps the discarded blocks.

## Important APIs/Data Structures
- `struct xrep_cow` stores scrub context, a file-offset bitmap of bad ranges, old-block bitmaps for regular or realtime blocks, the current CoW fork mapping, and refcount scan cursors.
- `struct xrep_cow_extent` describes a replacement staging extent.
- `xrep_bmap_cow()` is the repair entry point.
- `xrep_cow_find_bad()` and `xrep_cow_find_bad_rt()` scan regular AG or realtime group refcount/rmap metadata.
- `xrep_cow_mark_*` callbacks mark bad file-offset ranges for shared staging, missing staging records, or non-CoW rmap ownership.
- `xrep_cow_alloc()` and `xrep_cow_alloc_rt()` allocate replacement CoW staging space.
- `xrep_cow_replace_range()` and `xrep_cow_replace_mapping()` update the in-core CoW fork.

## Control Flow
`xrep_bmap_cow()` rejects unsupported filesystems or unsupported realtime cases, normalizes a non-extent CoW fork to an empty extent fork, joins the inode to the transaction, initializes bitmaps, and scans every CoW fork extent. Delalloc and written extents are skipped because they lack on-disk staging metadata or may already be under writeback.

For each unwritten real mapping, the code scans refcount records to find shared or missing CoW staging ownership and scans rmap records to find non-CoW ownership. Bad file offsets are accumulated in `bad_fileoffs`. The bitmap walker then allocates replacement staging extents, updates the CoW fork mapping, records old blocks, finishes deferred refcount work, and finally reaps old CoW blocks as COW-owned metadata.

## Dependencies
The file depends on XFS bmap, refcount, rmap, allocation, realtime allocation, transactions, AG/rtgroup repair setup, bitmaps, reaping helpers, quota reservations, error injection, and scrub common helpers. It requires rmapbt and reflink support.

## Integration Points
This is the repair counterpart for CoW fork bmap scrub. It uses repair AG/rtgroup initialization to get refcount/rmap cursors, uses `xrep_reap_fsblocks` or `xrep_reap_rtblocks` to dispose of old staging extents, and uses `xfs_refcount_alloc_cow_extent` to create correct on-disk CoW staging records for replacements.

## Risks
The repair cannot safely move written CoW extents because writeback may already have issued I/O. Large realtime allocation units are unsupported because partial writeback plus replacement has no safe solution. The function updates incore mappings under ILOCK assumptions; unexpected mapping changes would be corruption. Force rebuild can replace all unwritten mappings and therefore stresses ENOSPC and transaction reservation paths.

## Test/Build Signals
Build requires reflink/rmap support and realtime coverage for the rt path. Runtime tests should cover missing CoW refcount records, shared staging extents, non-CoW rmap owners, forced rebuild, delalloc/written extents being left alone, ENOSPC during replacement allocation, and reaping old blocks. Useful signals include `trace_xrep_cow_*` events and final clean CoW fork scrub results.
