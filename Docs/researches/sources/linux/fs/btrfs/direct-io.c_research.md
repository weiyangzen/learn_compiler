# Research: sources/linux/fs/btrfs/direct-io.c

## Purpose
This file implements Btrfs direct I/O on top of iomap. It maps direct reads and writes to extents, coordinates extent and direct-I/O locks, reserves space for direct writes, creates ordered extents, submits Btrfs bios, handles partial I/O, and falls back to buffered I/O when direct I/O is unsafe or unsupported.

## Important APIs and Data Structures
Public APIs are `btrfs_direct_write()`, `btrfs_direct_read()`, `btrfs_init_dio()`, and `btrfs_destroy_dio()`. Important internal structures are `struct btrfs_dio_data`, which tracks submitted bytes, data reservations, ordered extent, and NOCOW state; `struct btrfs_dio_private`, which embeds a `struct btrfs_bio`; the `btrfs_dio_bioset`; and the `iomap_ops`/`iomap_dio_ops` callbacks.

## Control Flow
`btrfs_dio_iomap_begin()` handles locking, writeback checks for compressed async extents, optional data reservation, extent lookup, fallback decisions for compressed or inline extents, direct-write COW/NOCOW mapping, and iomap construction. Direct writes choose NOCOW or prealloc when possible, otherwise allocate a new extent after data space was reserved before locking. Ordered extents are created for writes and split to match submitted bios when iomap faults or submits partial ranges. End I/O finishes ordered extents for writes or unlocks direct extents for reads, then hands completion back to iomap. Top-level read/write functions enforce alignment, NOWAIT semantics, page-fault retry rules, checksum/profile restrictions, and buffered fallback.

## Dependencies
The implementation depends on iomap direct I/O, Btrfs extent maps, ordered extents, delalloc space reservation, extent locking, file write helpers, transaction/extent allocation helpers, Btrfs bio submission, fsverity, page cache invalidation/writeback, and the block bio-set allocator.

## Integration Points
The VFS read/write iter paths call `btrfs_direct_read()` and `btrfs_direct_write()`. Delalloc-space code supplies reservation helpers. Ordered-data code completes direct write extents. Extent-map and extent-tree code provide physical mappings or new allocations. Buffered I/O paths receive fallback when alignment, checksum, compression, page-cache, RAID profile, or NOWAIT constraints prevent safe direct I/O.

## Risks
Deadlock avoidance drives much of the design: direct locks must precede extent locks, page faults are disabled around iomap operations, and buffered writeback/page-cache invalidation cannot be retried in some ordered-extent situations. Checksummed inodes fall back for writes because user buffers can change after checksum calculation. Non-single/RAID0 data profiles fall back to avoid zero-copy buffer changes producing different mirror contents. Partial I/O must split ordered extents correctly or cancel the unsubmitted remainder.

## Test and Build Signals
Build coverage requires iomap, Btrfs bio, ordered extent, delalloc, and extent-map support. Runtime signals include xfstests direct I/O coverage, NOWAIT returning `-EAGAIN` instead of blocking, aligned direct reads/writes succeeding on NODATASUM single/RAID0 profiles, safe fallback for compressed/inline/checksummed extents, no stale page-cache reads after buffered fallback, and clean bioset init/exit.
