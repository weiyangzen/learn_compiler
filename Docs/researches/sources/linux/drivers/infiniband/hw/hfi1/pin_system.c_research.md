# Research: sources/linux/drivers/infiniband/hw/hfi1/pin_system.c

## Purpose

This file implements system-memory page pinning for HFI1 user SDMA packets. It uses an MMU-aware red-black-tree cache to reuse pinned page ranges, evict cached pins when page limits are reached, and attach pinned pages to SDMA descriptors while protecting against invalidation races.

## Important APIs/Data Structures

- `struct sdma_mmu_node` wraps `struct mmu_rb_node` with the owning `hfi1_user_sdma_pkt_q`, pinned `struct page **pages`, and `npages`.
- `hfi1_init_system_pinning()` registers `sdma_rb_ops` with the HFI1 MMU RB layer for a user SDMA packet queue.
- `hfi1_free_system_pinning()` unregisters the MMU handler stored in `pq->handler`.
- `hfi1_add_pages_to_sdma_packet()` is the public packet-building entry point; it consumes `user_sdma_iovec` bytes and appends matching pages to a `user_sdma_txreq`.
- `sdma_rb_ops` provides `.filter`, `.evict`, and `.remove` callbacks for cache lookup, eviction, and invalidation cleanup.
- `sdma_mmu_rb_node_get()` and `sdma_mmu_rb_node_put()` are descriptor callbacks used to hold node references while SDMA owns a page mapping.

## Control Flow

- Initialization registers an MMU RB handler tied to the packet queue and port workqueue.
- `hfi1_add_pages_to_sdma_packet()` walks iovec entries until `pkt_data_remaining` is exhausted, advances `req->iov_idx` on fully consumed entries, and delegates each segment to `add_system_iovec_to_sdma_packet()`.
- `get_system_cache_entry()` aligns the requested userspace address range to page boundaries, searches the MMU RB cache, and either returns a covering node or inserts a new pinned range. If another thread inserts a conflicting range first, it retries on `-EEXIST`.
- `pin_system_pages()` allocates a page vector, evicts cached pages if `hfi1_can_pin_pages()` says the queue is over limit, then calls `hfi1_acquire_user_pages()` and records the pages in the node.
- `add_mapping_to_sdma_packet()` walks page boundaries in the cache entry and calls `sdma_txadd_page()` for each chunk. The final chunk associated with a cache entry carries the node context so descriptor completion drops the reference.
- MMU eviction or invalidation calls `sdma_rb_remove()`, which unpins pages, updates `pq->n_locked`, and frees the node.

## Dependencies

- HFI1 MMU RB infrastructure from `mmu_rb.h`.
- User SDMA request, iovec, txreq, and packet queue structures from `user_sdma.h`.
- HFI1 user-page helpers such as `hfi1_acquire_user_pages()`, `hfi1_release_user_pages()`, and `hfi1_can_pin_pages()`.
- Kernel MM, page, kref, atomic, spinlock, and allocation APIs.

## Integration Points

- User SDMA packet construction calls `hfi1_add_pages_to_sdma_packet()` when an iovec references system memory.
- The MMU notifier layer invalidates cached nodes when userspace mappings change, preventing stale DMA mappings.
- SDMA descriptor completion uses the get/put callbacks to keep cache nodes alive while hardware may still DMA from their pages.
- Queue-level accounting through `pq->n_locked` feeds global pin-limit enforcement and eviction pressure.

## Risks

- Reference ownership is subtle: cache lookup takes a safety kref before descriptor insertion, and descriptor callbacks may take additional references. A missing put leaks pins; a premature put risks use-after-free.
- Page count and length calculations depend on aligned start/end addresses. Off-by-one errors can miss a page or pin an empty range.
- `pin_system_pages()` must handle partial pin failures by releasing only the pages actually acquired.
- Cache fragmentation is expected; packet mapping must tolerate multiple cache entries for one iovec and multiple pages per entry.
- Concurrency with invalidation and insertion relies on MMU RB locks and `-EEXIST` retry behavior.

## Test/Build Signals

- Build signal: this file is sensitive to `mmu_rb_ops`, SDMA tx descriptor callback signatures, and user SDMA structure definitions.
- Runtime signal: user SDMA sends from system memory should advance `req->iov_idx`, consume `pkt_data_remaining`, and not grow `pq->n_locked` after requests complete and nodes are evicted.
- Stress signal: repeated sends across overlapping and unaligned user buffers should reuse cache entries without stale-page faults.
- Failure signal: pin-limit pressure should trigger `sdma_cache_evict()` and recover if enough cached pages are cleared; invalid user addresses should return `-EFAULT` or `-EINVAL`.
