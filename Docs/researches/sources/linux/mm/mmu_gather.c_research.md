# Research: sources/linux/mm/mmu_gather.c

## Purpose

`mmu_gather.c` implements the batching layer used while tearing down page tables and mappings. It gathers pages and page-table pages that cannot be freed until after the necessary TLB/cache invalidation, performs batched rmap removal when requested, and finishes the operation with the correct architecture TLB flushing and deferred freeing semantics.

## Important APIs/Data Structures

- Gather lifecycle: `tlb_gather_mmu()`, `tlb_gather_mmu_fullmm()`, `tlb_gather_mmu_vma()`, `tlb_flush_mmu()`, and `tlb_finish_mmu()`.
- Page removal: `__tlb_remove_folio_pages()` and `__tlb_remove_page_size()`.
- Rmap flushing under SMP: `tlb_flush_rmaps()`.
- Page-table removal: `tlb_remove_table()`, `tlb_remove_table_sync_one()`, and `tlb_remove_table_sync_rcu()`.
- Internal batching structures include `struct mmu_gather`, `struct mmu_gather_batch`, `struct mmu_table_batch`, encoded page pointers, and encoded page flags such as `ENCODED_PAGE_BIT_DELAY_RMAP` and `ENCODED_PAGE_BIT_NR_PAGES_NEXT`.

## Control Flow

Page gathering uses an embedded local batch first. `__tlb_remove_folio_pages_size()` encodes one page or a multi-page folio range, marks delayed rmap removal if requested, and asks the caller to flush when the active batch is nearly full or no new batch can be allocated. `tlb_next_batch()` either advances to an existing batch, allocates a new page-sized batch with `GFP_NOWAIT`, or refuses to grow further when delayed rmap constraints or the maximum batch count apply.

When a flush occurs, `tlb_flush_mmu()` first calls the architecture TLB-only flush and then frees gathered resources. `tlb_batch_pages_flush()` walks batches and `__tlb_batch_free_encoded_pages()` frees pages through `free_pages_and_swap_cache()`, periodically rescheduling to avoid soft lockups. Delayed rmap removals are completed after TLB flushing by `tlb_flush_rmaps()`.

Page-table freeing is conditional on `CONFIG_MMU_GATHER_TABLE_FREE`. `tlb_remove_table()` batches page-table pages when possible and flushes the table batch at `MAX_TABLE_BATCH`. If allocation fails, it invalidates immediately and frees a single table through an RCU or synchronous fallback path. RCU table freeing uses `call_rcu()`, while synchronization helpers cover software page-table walkers that rely on IRQ-disabled critical sections.

`__tlb_gather_mmu()` initializes the gather state, records whether this is a full address-space teardown, resets range tracking, initializes table batching, and increments the mm's pending TLB flush counter. `tlb_finish_mmu()` handles nested flush detection by promoting the operation to a full flush if necessary, flushes and frees all gathered state, releases extra batch pages, and decrements the pending counter.

## Dependencies

The file depends on MM page and folio APIs, swap cache freeing, rmap removal, page-table allocation/freeing helpers, RCU, SMP calls, hugetlb page sizing, architecture TLB hooks from `asm/tlb.h`, and configuration options such as `CONFIG_MMU_GATHER_NO_GATHER`, `CONFIG_MMU_GATHER_TABLE_FREE`, `CONFIG_MMU_GATHER_RCU_TABLE_FREE`, `CONFIG_PT_RECLAIM`, `CONFIG_MMU_GATHER_PAGE_SIZE`, and `CONFIG_SMP`.

## Integration Points

`mmu_gather` is used by unmap, munmap, mprotect protection changes, exit-time address-space teardown, page-table freeing, and hugetlb/THP paths that need flush-before-free ordering. `mmap.c` uses full-mm gather during `exit_mmap()`, and `mprotect.c` uses a gather while changing protections. Architecture code supplies the low-level TLB flush behavior and table-free implementation.

## Risks

- Freeing pages or page tables before the relevant TLB invalidation can create use-after-free through stale translations or lockless page-table walkers.
- Delayed rmap removal limits batching; starting multiple delayed-rmap batches would break the assumptions in `tlb_flush_rmaps()`.
- Nested TLB batching under non-exclusive locks can leave stale entries unless `tlb_finish_mmu()` forces a broad flush.
- Table batch allocation uses `GFP_NOWAIT`; the single-table fallback must preserve progress under memory pressure.
- Multi-page encoded entries consume two batch slots, so fullness checks must reserve space for the page plus count marker.

## Test/Build Signals

Build signals include all gather and table-free configuration combinations, SMP and non-SMP, RCU table freeing, page-table reclaim, hugetlb, and page-size tracking. Runtime signals include clean `munmap()`, `mremap()`, `mprotect()`, and process-exit teardown under debug VM options, no stale-TLB symptoms under parallel protection changes, no lockless page-table walker crashes, correct delayed rmap accounting, and absence of soft lockups during large unmaps.
