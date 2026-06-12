# Research: sources/linux/include/linux/rmap.h

## Purpose
This header declares the reverse mapping interface used by MM code to find and update virtual mappings that reference a folio/page. It covers anonymous VMA tracking, folio mapcount accounting, anonymous/file rmap add/remove helpers, page-table walking, unmap/migration operations, and rmap traversal callbacks. The file is active mainly under `CONFIG_MMU`; non-MMU builds get minimal stubs.

## Important APIs/Data Structures
Key data structures are `struct anon_vma`, `struct anon_vma_chain`, `struct page_vma_mapped_walk`, and `struct rmap_walk_control`. `anon_vma` owns the related anonymous VMA interval tree and an `rwsem`; `anon_vma_chain` links a VMA to an anon-vma tree. `page_vma_mapped_walk` stores state while walking PTE/PMD mappings for one folio/VMA pair. `rmap_walk_control` supplies callbacks for generic reverse-map traversal.

Important APIs include `folio_add_anon_rmap_*()`, `folio_add_file_rmap_*()`, `folio_remove_rmap_*()`, `folio_try_dup_anon_rmap_*()`, `folio_try_share_anon_rmap_*()`, `try_to_unmap()`, `try_to_migrate()`, `folio_referenced()`, `folio_mkclean()`, `remove_migration_ptes()`, `rmap_walk()`, and `folio_lock_anon_vma_read()`. `enum ttu_flags` controls unmap behavior such as huge PMD splitting, mlock ignoring, hwpoison conversion, and batched TLB flushing.

## Control Flow
Mapping insertion and removal paths call the folio rmap helpers after manipulating page tables. Fork and sharing paths use duplication/share helpers, which clear `PageAnonExclusive` only after checking DMA/GUP pin constraints. Reclaim, migration, and dirty-cleaning paths use `rmap_walk()` or `page_vma_mapped_walk()` to locate relevant page table entries and then update PTEs or migration entries. Mapcount updates differ for base pages, large folios, and huge mappings.

## Dependencies
The header depends heavily on MM internals: `mm.h`, `pagemap.h`, `memcontrol.h`, `memremap.h`, `rwsem.h`, highmem helpers, bit spinlocks, folio fields, page table levels, and VMA/MM structures. `CONFIG_MM_ID`, `CONFIG_PAGE_MAPCOUNT`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_GUP_FAST`, and `CONFIG_MMU` alter available helpers and accounting semantics.

## Integration Points
Callers are expected in page fault, fork/COW, reclaim, migration, KSM, swap, memory-failure, and page-cache writeback/cleaning code. The rmap walk callbacks let subsystem-specific code scan reverse mappings without embedding the anon/file VMA lookup logic. `anon_vma` locking integrates with `mmap_lock`, page-table locks, and folio mapcount state.

## Risks
This is concurrency-sensitive code: caller lock requirements around page-table locks, anon-vma locks, and write-protect sequencing must be honored. Exclusive anonymous mappings can only be downgraded safely after DMA/GUP pin checks and memory barriers. The local snapshot contains duplicated conditional text around `folio_dup_file_rmap_pmd()` and a duplicated comment line in the large-mapcount section; this should be treated as a build-review signal for this source copy. Misusing `TTU_BATCH_FLUSH` without a final flush can leave stale TLB state.

## Test/Build Signals
Useful signals include MM-focused builds with `CONFIG_MMU`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_MM_ID`, `CONFIG_PAGE_MAPCOUNT`, and debug VM options. Runtime coverage should include fork/COW, THP split/migration, reclaim, KSM, hwpoison, and GUP-pinned anonymous pages. Header compilation can catch the local duplicated preprocessor section.
