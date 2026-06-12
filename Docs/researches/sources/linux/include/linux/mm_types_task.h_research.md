# Research: sources/linux/include/linux/mm_types_task.h

## Purpose
This header isolates small MM-related types embedded in `struct task_struct` or scheduler-adjacent state. It avoids pulling the full `mm_types.h` dependency graph into scheduler headers.

## Important APIs/data structures
- The resident page counter enum defines `MM_FILEPAGES`, `MM_ANONPAGES`, `MM_SWAPENTS`, `MM_SHMEMPAGES`, and `NR_MM_COUNTERS`.
- `struct page_frag` describes a fragment within a page by page pointer, offset, and size, with 16-bit or 32-bit fields based on word and page size.
- `struct page_frag_cache` stores an encoded page pointer plus page-fragment allocation offset and biased page count for efficient fragment reuse.
- `struct tlbflush_unmap_batch` conditionally embeds architecture TLB batch data and tracks whether a flush is required and whether unmapped entries were writable.
- `struct lazy_mmu_state` tracks nested lazy-MMU enable and pause counts.

## Control flow
The header does not drive runtime flow directly. It defines the state used by fragment allocators, RSS accounting, and batched TLB flushing. When `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH` is enabled, generic unmap code can mark a batch pending and later rely on architecture flush hooks to complete invalidation before I/O or reuse.

## Dependencies
It depends on alignment helpers, base types, `asm/page.h`, and optionally `asm/tlbbatch.h`. The `ALLOC_SPLIT_PTLOCKS` macro depends on spinlock size relative to word size but avoids including the full spinlock type here.

## Integration points
The resident counter enum must stay synchronized with `resident_page_types[]` in `kernel/fork.c`. Page-fragment structures are shared with networking and other page-fragment users. TLB batch state is shared between generic unmap code and architecture-specific TLB implementations.

## Risks
Changing counter order breaks accounting consumers that rely on enum indexes. Fragment field sizing is architecture-sensitive; overflow bugs are possible if assumptions about `PAGE_SIZE`, offsets, or cache max size change. TLB batching is correctness-critical because stale writable entries can corrupt data if dirty PTEs are unmapped and I/O begins before flushing.

## Test/build signals
Build coverage should include 32-bit and 64-bit configs, small and large page sizes, and both enabled/disabled `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH`. Runtime signals include RSS accounting stability, page-fragment allocator users, network page-frag paths, and unmap-heavy workloads with TLB batching.
