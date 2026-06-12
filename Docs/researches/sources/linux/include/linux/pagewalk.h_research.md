# Research: sources/linux/include/linux/pagewalk.h

## Purpose
Defines generic page-table walking interfaces and callback structures for user, kernel, VMA, mapping, and folio-level walks. It lets callers inspect or install entries across page-table levels without open-coding architecture traversal.

## Important APIs/Data Structures
`struct mm_walk_ops` contains callbacks for PGD/P4D/PUD/PMD/PTE entries, holes, hugetlb entries, VMA filtering, pre/post VMA hooks, and optional PTE installation. `enum page_walk_lock` describes locking expectations. `enum page_walk_action` lets callbacks request subtree descent, continuation, or retry. `struct mm_walk` carries traversal state. Folio walk support is described by `folio_walk_flags_t`, `FW_ZEROPAGE`, `enum folio_walk_level`, and `struct folio_walk`.

## Control Flow
Callers supply operations to `walk_page_range()`, `walk_kernel_page_table_range()`, `walk_page_range_vma()`, `walk_page_vma()`, or `walk_page_mapping()`. During callbacks, handlers can modify `walk->action` to descend, skip, or revisit. `folio_walk_start()` returns a folio with page-table lock state captured; `folio_walk_end()` unlocks and unmaps when needed.

## Dependencies
Includes `linux/mm.h` for MM, VMA, page-table, folio, and spinlock types. It references hugetlb, folded page-table levels, VMA locks, and page-table mapping helpers.

## Integration Points
Used by memory introspection, migration, NUMA, procfs, reclaim, and architecture code that needs structured page-table traversal. The PTE installation hook integrates with user memory population paths.

## Risks
The callback contract is lock-sensitive, especially hugetlb callbacks that may drop and retake VMA locks. `install_pte` is restricted to user memory and excludes hugetlb. Forgetting `folio_walk_end()` leaves locks or mappings held.

## Test/Build Signals
Build coverage should include folded and non-folded page-table configurations and hugetlb. Runtime signals include correct callback ordering, hole depth reporting, lockdep behavior around VMA/page-table locks, and successful lockless kernel walks where supported.
