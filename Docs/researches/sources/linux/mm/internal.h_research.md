# Research: sources/linux/mm/internal.h

## Purpose
`internal.h` is the broad private contract header for Linux MM implementation files. It centralizes internal data structures, inline helpers, flags, and cross-file declarations that should not be public kernel APIs.

## Important APIs and Data Structures
Major structures include `struct pagetable_move_control`, `struct alloc_context`, `struct compact_control`, `struct capture_control`, and `struct migration_target_control`. Important helper groups cover VMA lifecycle (`mmap_file()`, `vma_close()`), anon-vma locking and preparation, PTE batching (`folio_pte_batch_flags()`, `swap_pte_batch()`), buddy allocator inspection (`buddy_order()`, `page_is_buddy()`, `find_buddy_page_pfn()`), compound folio setup (`folio_set_order()`, `prep_compound_head()`, `init_compound_tail()`), sparsemem section setup, mlock handling, VMA address calculations, GUP internal flags and `gup_must_unshare()`, soft-dirty checks, ioremap/remap preparation, MMU notifier wrappers, and shrinker/debug helpers.

## Control Flow
As a header, it does not define one runtime flow. Its inline helpers enforce local control decisions used by callers: validating mmap hooks after failure, deciding when page-fault paths may drop locks for I/O, scanning batches of equivalent PTEs or swap entries, validating buddy merge candidates, selecting whether GUP must trigger COW unsharing, and wrapping MMU notifier calls around young-bit clearing.

## Dependencies
The header includes core MM, page-cache, swap, rmap, pagewalk, leafops, mmu-notifier, and local `vma.h` definitions. Many declarations point to sibling MM implementation files, including memory, vmscan, rmap, khugepaged, page_alloc, sparse, compaction, CMA, util, vmalloc, GUP, huge_memory, memory-failure, mremap, pagewalk, and mmap code.

## Integration Points
Every listed C file in this work item that needs private MM hooks includes or relies on this header indirectly. `hugetlb_vmemmap.c` uses compound-tail and memory accounting contracts. `hwpoison-inject.c` uses memory-failure filter declarations. `ioremap.c` is adjacent to the `simple_ioremap_prepare()` and `io_remap_pfn_range_prepare()` contracts declared here.

## Risks
Because this is a dense private ABI between MM files, small inline changes can affect unrelated subsystems. Locking comments are part of the contract, especially for page-table moves, anon-vma locks, mlock paths, and rmap unlock handling. Several helpers have architecture or Kconfig-sensitive behavior; missing guards can break no-MMU, sparsemem, NUMA, memory-failure, shrinker-debug, or MMU-notifier builds.

## Test and Build Signals
The strongest build signal is broad kernel compilation across many configurations. Specific paths are gated by `CONFIG_MMU`, `CONFIG_NUMA`, `CONFIG_SPARSEMEM`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_COMPACTION`, `CONFIG_CMA`, `CONFIG_MEMORY_FAILURE`, `CONFIG_DEFERRED_STRUCT_PAGE_INIT`, `CONFIG_DEBUG_MEMORY_INIT`, `CONFIG_SHRINKER_DEBUG`, and `CONFIG_MMU_NOTIFIER`. Runtime signals usually surface in subsystem tests for page faults, migration, reclaim, compaction, memory failure, mmap/remap, GUP, and vmalloc rather than in this header directly.
