# Research: sources/linux/block/blk-map.c

## Purpose
This file maps user-space, kernel-space, and iterator-backed buffers into block passthrough requests. It decides between zero-copy mapping and bounce-buffer copying, appends the resulting bios to a request, and later tears the mappings down.

## Important APIs/Data Structures
Important exported APIs are `blk_rq_append_bio()`, `blk_rq_map_user_iov()`, `blk_rq_map_user()`, `blk_rq_map_user_io()`, `blk_rq_unmap_user()`, and `blk_rq_map_kern()`. Transient mapping metadata is carried in `struct bio_map_data`, which stores a private copy of the original `iov_iter`, ownership flags for allocated pages, and null-mapping state. Internally the file uses helper families for copy-based mapping (`bio_copy_user_iov()`, `bio_copy_kern()`), direct page pinning (`bio_map_user_iov()`), and kernel virtual mappings (`bio_map_kern()`).

## Control Flow
The core append primitive, `blk_rq_append_bio()`, validates the bio against queue limits via `bio_split_io_at()` and merge rules before linking it into `rq->bio` / `rq->biotail`. User mapping starts in `blk_rq_map_user_iov()`, which chooses between direct mapping, bvec reuse, or copying based on DMA alignment, iterator type, queue virtual-boundary constraints, and optional `rq_map_data`. Copy paths allocate pages, copy data in for writes, and stash `bio_map_data` in `bio->bi_private`; direct-map paths pin and attach existing pages. Completion or error cleanup runs through `blk_rq_unmap_user()`, which either copies read data back to user space and frees owned pages or simply releases pinned pages and integrity mappings.

## Dependencies
The file depends on bio allocation helpers, queue-limit validation from the merge code, user iterator import/pinning utilities, integrity mapping helpers, and architecture-specific vmap invalidation for vmalloc-backed kernel buffers. It also assumes passthrough requests are responsible for calling the unmap side while still in an appropriate process context.

## Integration Points
This code is the buffer-marshalling layer used by block ioctls and passthrough request issuers such as SG-style interfaces. It interacts directly with `blk-merge.c` through `bio_split_io_at()` and `ll_back_merge_fn()`, and with bio completion paths through custom `bi_end_io` handlers for copied or vmalloc-backed buffers.

## Risks
The most delicate paths are the copied-user cases because they combine page allocation, iterator lifetime preservation, and possible read-back into user space after completion. The comments call out that workqueue context cannot safely copy into an arbitrary userspace address, so orphaned requests return `-EINTR` instead. There is also an intentional fallback from direct mapping to copying when a bio would need splitting, which protects drivers but makes behavior dependent on accurate limit checks.

## Test/Build Signals
Build signals are successful export of the mapping helpers and clean linkage against iterator, bio, and integrity APIs. Runtime signals include correct handling of aligned zero-copy SG I/O, fallback copying for misaligned or stack-backed buffers, successful read-back on READ requests, and clean resource release through `blk_rq_unmap_user()` after completion or early failure.
