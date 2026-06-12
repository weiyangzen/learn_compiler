# Research: sources/linux/drivers/md/dm-vdo/block-map.c

## Purpose

This file implements VDO's block map: the logical-block to physical-block mapping tree, its per-zone in-memory tree pages, and the block-map page cache used for leaf pages stored on disk. It also manages dirty-page aging, page writeback, tree growth, forest traversal, zone drain/resume, and the mapping read/update operations used by `data_vio` request processing.

## Important APIs/Data Structures

- Public entry points include `vdo_get_page`, `vdo_release_page_completion`, `vdo_request_page_write`, `vdo_find_block_map_slot`, `vdo_get_mapped_block`, `vdo_put_mapped_block`, `vdo_decode_block_map`, `vdo_drain_block_map`, `vdo_resume_block_map`, and `vdo_get_block_map_statistics`.
- `struct forest`, `struct block_map_tree`, `struct block_map_tree_segment`, and `struct tree_page` hold the in-memory arboreal block map roots and interior pages.
- `struct vdo_page_cache`, `struct page_info`, and `struct vdo_page_completion` implement the asynchronous cache for block-map leaf pages.
- `struct dirty_lists` tracks cache and tree pages by recovery-journal era so old dirty metadata is forced out before recovery work grows too large.
- `struct tree_lock` in `data_vio` records path slots while walking or allocating pages and uses `block_map_zone->loading_pages` to serialize competing loads/allocations.

## Control Flow

- `vdo_find_block_map_slot()` computes the root, interior-page indexes, and leaf slot for a `data_vio`. It walks already loaded tree pages, loads missing ancestors with `load_block_map_page()`, and allocates missing ancestors for writable non-discard requests through `allocate_block_map_page()`.
- Page-cache requests enter through `vdo_get_page()`. A resident valid page completes immediately; an incoming/outgoing page queues waiters; a free page starts `launch_page_load()`; if no page is free, `discard_page_for_completion()` schedules LRU eviction and dirty writeback.
- Cache writeback flushes the lower layer first in `save_pages()`, then `write_pages()` writes each outgoing page. Completion paths validate torn-write initialization, release recovery-journal references, wake page waiters, and possibly continue eviction.
- Tree-page allocation journals the new mapping, sets the new block-map page reference count, releases the allocation lock, writes the parent tree entry, wakes waiters, and repeats toward the leaf.
- `vdo_get_mapped_block()` fetches the leaf block-map page and decodes the slot into `data_vio->mapped`; `vdo_put_mapped_block()` fetches a writable page and updates the slot using `vdo_update_block_map_page()`.
- Drain checks complete only when active lookups, flush waiters, VIO pool activity, and page-cache I/O counts have all gone idle.

## Dependencies

- VDO internals: `action-manager`, `admin-state`, `completion`, `data-vio`, `encodings`, `int-map`, `io-submitter`, `physical-zone`, `recovery-journal`, `slab-depot`, `vio`, and `wait-queue`.
- Kernel APIs: `bio`, block request flags, linked lists, ratelimited logging, and memory primitives.
- Encoded block-map pages are validated and formatted through helpers from `encodings.h`, including nonce/PBN checks.
- Recovery-journal references are acquired and released to keep dirty metadata recoverable until block-map pages are persisted.

## Integration Points

- `data-vio.c` depends on this file for locating a logical block's block-map slot, reading the current mapping, and committing a new mapping after reference count updates.
- The recovery journal calls `vdo_advance_block_map_era()` and receives block-map allocation/data-remapping entries coordinated here.
- Admin paths call decode/record/grow/drain/resume/free functions to create the map from persistent state, serialize state back out, or quiesce zones.
- The physical allocator and slab depot are used when new block-map pages must be allocated and protected by PBN locks.
- Statistics consumers receive aggregated page-cache counters through `vdo_get_block_map_statistics()`.

## Risks

- Thread affinity is central: normal operations must run on the owning logical-zone thread, while load/save setup has admin-thread constraints. Calling paths from the wrong thread can corrupt lock-free per-zone state.
- The page cache has many transient states (`PS_INCOMING`, `PS_OUTGOING`, deferred writes, dirty pages, waiters, busy counts). Missed state transitions can leak waiters, lose dirty data, or reuse a page while I/O is active.
- Recovery-journal reference handling is delicate. Dropping a reference too early can make recovery impossible; failing to drop it can pin old journal blocks.
- Dirty era and generation arithmetic wraps in small integer spaces, so off-by-one or underflow errors can force read-only mode.
- Allocation and loading are serialized with `loading_pages`; lock release/waiter notification bugs could deadlock all requests for a subtree.

## Test/Build Signals

- Build signal: successful compilation must resolve the dense cross-file contracts with `data-vio.h`, `encodings.h`, `recovery-journal.h`, `slab-depot.h`, `vio.h`, and `wait-queue.h`.
- Runtime signal: block-map stats should show cache hits, loads, saves, flushes, pressure, and failed I/O counters moving consistently with workload.
- Behavioral signal: reads from unmapped blocks return zero mappings, writes allocate missing tree pages, discards of unallocated pages complete without allocation, and growth replaces the forest only after preparation.
- Failure signal: invalid page headers, invalid tree entries, metadata I/O errors, or generation assertions should log an error and transition the VDO or zone into read-only/draining behavior rather than continuing with corrupt metadata.
