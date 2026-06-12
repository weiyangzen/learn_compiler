# Research: sources/linux/include/linux/mm_inline.h

## Purpose

This header provides performance-sensitive inline helpers for core memory-management paths. Its main areas are LRU classification/accounting, multi-generational LRU integration, VMA anonymous-name reference handling, TLB flush-pending state, userfaultfd write-protect marker propagation, VMA recency checks, and contiguous page-array detection.

## Important APIs/Data Structures

- `folio_is_file_lru()` classifies folios as file or anonymous LRU based on `folio_test_swapbacked()`.
- `__update_lru_size()` and `update_lru_size()` maintain lruvec and zone LRU counters, with optional memcg accounting.
- `__folio_clear_lru_flags()` and `folio_lru_list()` clear or compute LRU list membership from folio flags.
- Under `CONFIG_LRU_GEN`, helpers expose generational LRU state, sequence/gen conversions, tiers, ref extraction, size updates, add/delete paths, and migration of LRU reference bits. Disabled builds provide false/no-op stubs.
- `lruvec_add_folio()`, `lruvec_add_folio_tail()`, and `lruvec_del_folio()` update accounting and lists, delegating to generational LRU when enabled.
- Under `CONFIG_ANON_VMA_NAME`, helper functions get/put/reuse/duplicate/free/compare anonymous VMA names; disabled builds provide no-op or always-equal stubs.
- TLB helpers initialize, increment, decrement, and test `mm->tlb_flush_pending`.
- MMU-only helpers include `copy_pte_marker()`, `pte_install_uffd_wp_if_needed()`, and `vma_has_recency()`.
- `num_pages_contiguous()` counts how many leading page pointers are physically/structurally contiguous and remain in the same section.

## Control Flow

Folio LRU insertion computes the target LRU list, validates the folio/lruvec match, attempts a generational LRU add, and falls back to classic list insertion plus counter updates. Deletion mirrors that path by trying generational removal before classic list removal and counter decrement. TLB flush-pending helpers coordinate a writer that increments before PTE changes and decrements after TLB invalidation with readers that check the counter under page-table-lock ordering. Userfaultfd marker installation only writes a marker when the old PTE carried uffd-wp state and the VMA requires marker preservation.

## Dependencies

The file includes atomic operations, huge-MM definitions, MM types, swap helpers, string helpers, userfaultfd internals, and leaf operations. It depends on folio flags, lruvec structures, memcg hooks, generational LRU fields, VMA structures, PTE marker helpers, page-table primitives, and page section metadata.

## Integration Points

This header is used by page reclaim, page cache release, folio migration, memory control groups, userfaultfd write-protection, TLB shootdown coordination, anonymous VMA naming, and GUP/page-array batching code. Because the helpers are inline, they sit directly on hot paths such as folio LRU add/delete and fault-time marker handling.

## Risks

LRU accounting must stay balanced across classic and generational paths. The code assumes lruvec locks and page-table locks are held in specific places; violating those contracts can corrupt lists or create stale TLB decisions. Generational LRU flag manipulation shares bits with active/workingset/reference state, so mask changes are high risk. `pte_install_uffd_wp_if_needed()` must only run after the PTE is cleared and with the page-table lock held. `num_pages_contiguous()` returns structural contiguity and can be smaller than PFN contiguity on sparse configurations.

## Test/Build Signals

Build signals include coverage under `CONFIG_LRU_GEN`, `CONFIG_MEMCG`, `CONFIG_ANON_VMA_NAME`, `CONFIG_MMU`, and disabled variants. Runtime signals include balanced LRU counters after folio add/delete, reclaim behavior under generational and classic LRU, anon-name refcount tests, userfaultfd write-protect marker fork/zap behavior, TLB flush-pending race tests, and contiguous page batching on sparse-memory configurations.
