# Research: sources/linux/mm/rmap.c

## Purpose

`rmap.c` implements reverse mapping for memory folios: it tracks and walks mappings from folios back to VMAs and page-table entries. It manages anonymous VMA trees, mapcount accounting, referenced and dirty/write-protect scans, reclaim unmapping, migration entry installation, device-exclusive mappings, and generic rmap walkers for anonymous, KSM, file-backed, THP, and hugetlb cases.

## Important APIs and Data Structures

- Anon-vma lifecycle: `__anon_vma_prepare()`, `anon_vma_clone()`, `anon_vma_fork()`, `unlink_anon_vmas()`, `anon_vma_init()`, and `__put_anon_vma()`.
- Lock/reference helpers: `folio_get_anon_vma()` and `folio_lock_anon_vma_read()`.
- Address and page-table lookup helpers: `page_address_in_vma()` and `mm_find_pmd()`.
- Reference/dirty APIs: `folio_referenced()`, `folio_mkclean()`, `mapping_wrprotect_range()`, and `pfn_mkclean_range()`.
- Rmap add/remove APIs: `folio_add_anon_rmap_ptes()`, `folio_add_anon_rmap_pmd()`, `folio_add_new_anon_rmap()`, `folio_add_file_rmap_ptes()`, `folio_add_file_rmap_pmd()`, `folio_add_file_rmap_pud()`, `folio_remove_rmap_ptes()`, `folio_remove_rmap_pmd()`, and `folio_remove_rmap_pud()`.
- Reclaim/migration APIs: `try_to_unmap()`, `try_to_migrate()`, TLB batch helpers, and optional `make_device_exclusive()`.
- Walkers: `rmap_walk()`, `rmap_walk_locked()`, `rmap_walk_anon()`, `rmap_walk_file()`, and `__rmap_walk_file()`.
- Core data structures include `struct anon_vma`, `struct anon_vma_chain`, `struct rmap_walk_control`, `struct page_vma_mapped_walk`, `struct folio_referenced_arg`, and `struct wrprotect_file_state`.

## Control Flow

Anonymous VMA setup begins with `__anon_vma_prepare()`, which either reuses a mergeable anon-vma or allocates a new root, then links it into the VMA and interval tree under anon-vma and page-table locks. VMA clone and fork paths duplicate anon-vma chains, optionally reuse detached anon-vmas, or add a child anon-vma rooted at the parent. `unlink_anon_vmas()` removes interval-tree links, decrements active/child counts, clears `vma->anon_vma`, and frees now-empty anon-vmas after dropping the write lock.

Rmap walks dispatch through `rmap_walk()`. Anonymous folios lock the anon-vma root and iterate `anon_vma_interval_tree`; file-backed folios lock `mapping->i_mmap` and iterate the VMA interval tree. Each walk invokes a callback and optional invalid-VMA and done predicates.

Reference checks use `folio_referenced_one()` to walk PTEs/PMDs, handle mlocked VMAs, clear young/accessed bits, integrate LRU generation look-around, and aggregate VMA flags. Dirty/write-protect paths use `page_vma_mkclean_one()` with MMU notifier ranges to clear writable/dirty PTEs or PMDs and reinstall clean read-only entries.

Mapping accounting flows through `__folio_add_rmap()` and `__folio_remove_rmap()`. These update per-page and entire-folio mapcounts, large-folio mapcount state, `_nr_pages_mapped`, PMD/PUD mapped statistics, mlock state, deferred split decisions, and LRU/node statistics. Anonymous additions also set or verify anon mapping/index state and handle `PageAnonExclusive`.

`try_to_unmap()` walks all mappings of a locked folio and clears page-table entries for reclaim or poisoning. It coordinates MMU notifier invalidation, mlock refusal unless ignored, hugepage handling, batched TLB flushes, dirty marking, swap entry installation for anonymous swap-backed folios, MADV_FREE discard checks, uffd-wp marker preservation, RSS accounting, rmap removal, and folio reference drops.

`try_to_migrate()` is similar but replaces mappings with migration entries, preserving writable, dirty, young, soft-dirty, uffd-wp, and anon-exclusive state. It rejects unsupported flag combinations and skips temporary stack VMAs for anonymous migration. With device-private support, `make_device_exclusive()` converts a writable anonymous PTE into a device-exclusive PFN swap entry after GUP, folio locking, notifier invalidation, and a verifying second page-table walk.

## Dependencies

The file depends on core MM, page cache, swap, KSM, memcg, MMU notifier, migration, hugetlb, THP, page idle, device memory, userfaultfd, OOM helpers, architecture TLB APIs, and trace events for migration. Many paths are gated by `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_DEVICE_PRIVATE`, and `CONFIG_HUGETLB_PAGE`.

## Integration Points

Fault, fork, VMA split/merge/remap, reclaim, migration, KSM, swapoff, writeback, filesystem DAX-like PFN mappings, MMU notifier clients, userfaultfd, memcg reclaim, mlock, and hugetlb all integrate through this file. The rmap walkers are callback-based so reclaim, reference aging, write-protect, and migration code share traversal logic while applying different per-mapping operations.

## Risks

Rmap correctness is lock-order and lifetime sensitive. Anon-vma objects use RCU-safe slab reuse, refcounts, and root rwsems; missed barriers or locks can cause use-after-free or missed mappings. Mapcount and `_nr_pages_mapped` accounting must stay consistent for small folios, large folios, PMD/PUD mappings, and `CONFIG_NO_PAGE_MAPCOUNT`. TLB batching requires flushes before I/O or freeing to avoid stale writable translations and data leakage. `try_to_unmap_one()` has many restore-on-failure paths; losing soft-dirty, uffd-wp, dirty, or anon-exclusive state would cause ABI or data integrity bugs. Device-exclusive conversion explicitly does not solve preexisting GUP references.

## Test and Build Signals

Build coverage should include THP on/off, hugetlb, device-private memory, KSM, batched TLB flush support, and page-mapcount variants. Runtime validation should stress fork/COW, VMA split/merge/remap, reclaim under mlock, swapout and swapin, migration of anonymous/file/THP folios, dirty writeback with `folio_mkclean()`, userfaultfd write-protect preservation, MADV_FREE, memory poisoning, and MMU notifier clients. Warnings such as `VM_WARN_ON_FOLIO`, `VM_BUG_ON_FOLIO`, and tracepoints for migration are important failure signals.
