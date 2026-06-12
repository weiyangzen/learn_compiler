# Research: sources/linux/mm/pagewalk.c

## Purpose
`pagewalk.c` provides generic page-table walking APIs. Callers supply `mm_walk_ops` callbacks for PGD/P4D/PUD/PMD/PTE, holes, hugetlb entries, and VMA staging, and the walker handles hierarchy traversal, VMA iteration, locking expectations, huge-page splitting, and optional internal PTE installation.

## Important APIs and Data Structures
- Public safe APIs include `walk_page_range()`, `walk_kernel_page_table_range()`, `walk_kernel_page_table_range_lockless()`, `walk_page_range_debug()`, `walk_page_range_vma()`, `walk_page_vma()`, and `walk_page_mapping()`.
- Internal/unsafe APIs include `walk_page_range_mm_unsafe()` and `walk_page_range_vma_unsafe()` for MM code that may install PTEs.
- `struct mm_walk` carries current `mm`, `vma`, optional `pgd`, callback ops, action state, and private data.
- `folio_walk_start()` finds and locks the page-table entry mapping a single address to a folio.

## Control Flow
The walker descends from PGD to PTE, invoking callbacks at each configured level. Missing entries call `pte_hole()` unless internal `install_pte` requests allocation of lower tables. Huge PMD/PUD entries are offered to level callbacks before optional splitting when lower handlers exist. VMA-based walks iterate VMAs and gaps, run `test_walk()`, `pre_vma()`, and `post_vma()`, and handle hugetlb VMAs through `walk_hugetlb_range()`. Safe exported APIs reject `install_pte`; unsafe ones permit it for internal MM code.

## Dependencies
The file depends on page-table folding, huge-page and hugetlb helpers, mmap/VMA locking, per-VMA lock verification, TLB/cache update hooks, VMA interval trees for mappings, and folio/page lookup helpers such as `vm_normal_page()`.

## Integration Points
Many MM subsystems use these APIs to inspect or modify mappings without hand-writing page-table descent. Kernel page-table dump/debug users use the no-VMA paths. File-backed reverse mapping users can call `walk_page_mapping()` while holding `mapping->i_mmap_rwsem`. `folio_walk_start()` supports short-term lookup of a mapped folio while retaining the relevant page-table lock.

## Risks
Locking requirements differ sharply across APIs: user VMA walks require mmap/per-VMA locks, kernel lockless walks require exclusive external protection, and mapping walks cannot assume stable mutable VMA flags. Callback `ACTION_AGAIN` restart behavior is needed for concurrent table changes. PTE installation is intentionally barred from exported safe APIs. Hugetlb PTE modification after `folio_walk_start()` requires extra care.

## Test/Build Signals
Build coverage depends on hugetlb, page-table folding levels, per-VMA locks, and architecture page-table helpers. Runtime signals include `-EINVAL` for invalid ranges or unsafe ops, lockdep assertions for missing locks, callback traversal ordering, and WARNs when folio walking sees invalid addresses or impossible leaf/table states.
