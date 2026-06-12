# Research: sources/linux/fs/xfs/xfs_reflink.c

## Purpose
`xfs_reflink.c` implements XFS shared-block semantics: detecting shared extents, staging copy-on-write blocks, remapping completed CoW writes, cloning/deduping file ranges, maintaining inode reflink flags, unsharing data, and supporting realtime reflink constraints.

## Important APIs/Data Structures
- `xfs_reflink_find_shared` and `xfs_reflink_find_rtshared` query data-device or realtime refcount btrees for shared physical ranges.
- `xfs_reflink_trim_around_shared` and `xfs_bmap_trim_cow` trim mappings to shared/unshared boundaries for write preparation.
- `xfs_reflink_allocate_cow`, `xfs_reflink_fill_cow_hole`, `xfs_reflink_fill_delalloc`, and `xfs_reflink_convert_unwritten` manage CoW fork reservations and unwritten-to-written conversion.
- `xfs_reflink_cancel_cow_blocks` and `xfs_reflink_cancel_cow_range` remove CoW fork delalloc/unwritten/real extents and free orphan records.
- `xfs_reflink_end_cow_extent_locked`, `xfs_reflink_end_cow`, and `xfs_reflink_end_atomic_cow` move completed CoW extents from the CoW fork to the data fork.
- `xfs_reflink_remap_prep`, `xfs_reflink_remap_blocks`, `xfs_reflink_remap_extent`, and `xfs_reflink_update_dest` implement clone/dedupe block sharing and destination size/hint updates.
- `xfs_reflink_inode_has_shared_extents`, `xfs_reflink_clear_inode_flag`, `xfs_reflink_unshare`, and `xfs_reflink_supports_rextsize` maintain inode state and feature constraints.

## Control Flow
Write preparation trims the data mapping to shared boundaries and allocates or finds a matching CoW fork extent. Buffered writes may leave unwritten CoW extents until writeback; direct I/O can request immediate conversion. After I/O succeeds, `xfs_reflink_end_cow` walks the range, starts one transaction per remapped extent, unmaps any old data fork mapping, decreases its refcount, frees the CoW orphan record, maps the new blocks into the data fork, updates quota, and deletes the CoW fork mapping. Atomic CoW uses one large transaction to remap all extents together.

## Dependencies
This file depends on bmap and btree APIs, refcount btree operations, transaction reservation, deferred refcount updates, quota accounting, iomap/DAX unshare helpers, inode locks, page-cache flushing, AG and realtime group infrastructure, metadata reservations, and health marking.

## Integration Points
Writeback and direct I/O completion call CoW conversion and end-CoW paths. VFS remap operations call `xfs_reflink_remap_prep`, `xfs_reflink_remap_blocks`, and destination update helpers. Refcount item code logs refcount increases/decreases scheduled here. Quota code receives block count adjustments during remap and CoW completion. Realtime allocation/grow code depends on `xfs_reflink_supports_rextsize`.

## Risks
CoW remap correctness depends on not replacing data fork mappings until new data is written. Races with writeback, direct I/O, truncate, and remap are controlled by inode locks, mmap locks, page writeback state, and DIO counts. Clone/dedupe rejects data-vs-realtime and DAX-vs-non-DAX mismatches and must handle partial EOF blocks to avoid stale data exposure. Quota and refcount updates must match every map/unmap transition, including delalloc replacements and realtime blocks.

## Test/Build Signals
Signals include buffered and direct reflink writes, overlapping AIO write completion, clone and dedupe over holes/unwritten/written extents, partial EOF clone/dedupe cases, post-EOF zeroing, clearing reflink flags after unshare, CoW recovery after crash, atomic CoW limits, and realtime reflink with rtgroups and one-fsblock realtime extents.
