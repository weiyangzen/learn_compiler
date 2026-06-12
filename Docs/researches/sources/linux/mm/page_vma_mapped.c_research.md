# Research: sources/linux/mm/page_vma_mapped.c

## Purpose
`page_vma_mapped.c` finds whether a target page or folio PFN range is mapped in a specific VMA. It is a reverse-mapping helper that returns locked page-table entries for normal PTEs, PMD-mapped THPs, migration entries, device-private entries, and hugetlb mappings.

## Important APIs and Data Structures
- `page_vma_mapped_walk()` is the main iterator over possible mappings described by `struct page_vma_mapped_walk`.
- `page_vma_mapped_walk_done()` is called through `not_found()` or by callers to release locks/unmap PTEs.
- `map_pte()` maps and optionally locks a PTE page table, handling sync and lockless modes.
- `check_pte()` and `check_pmd()` validate PFN-range overlap.
- `page_mapped_in_vma()` is available under `CONFIG_MEMORY_FAILURE`.

## Control Flow
The walk first handles hugetlb VMAs with `hugetlb_walk()` and huge PTE locking. For normal VMAs, it bounds the scan to the address range where the folio can appear, descends PGD/P4D/PUD/PMD levels, handles PMD THP or PMD migration entries under the PMD lock, synchronizes with PMD zaps when requested, then maps PTEs. PTE iteration advances within a PMD page table, revalidates PMD stability before locking in lockless mode, and returns true whenever the entry overlaps the target PFN range.

## Dependencies
The file depends on rmap data structures, hugetlb helpers, THP and migration entry support, softleaf swap/device-private encodings, pte offset mapping helpers, PMD/PTE locks, and VMA address helpers from internal MM headers.

## Integration Points
Idle page tracking, reclaim, migration, memory failure, and other rmap walkers use this iterator to locate concrete mappings. It cooperates with `rmap_walk()` callers that already hold page or mapping locks and with hugetlb callers holding `i_mmap_rwsem`.

## Risks
Concurrent page-table changes are central to this code. Lockless PTE lookup must revalidate the PMD value, and crossing a page-table boundary requires unmapping and restart. Device-private and migration entries are only valid under matching flags. Callers that stop early must call the done helper to release locks. Address arithmetic must avoid overflow, handled by `step_forward()`.

## Test/Build Signals
Build coverage varies with hugetlb, THP, migration, device-private memory, and memory failure configuration. Runtime signals include correct mapping detection for PTE-mapped THP, PMD THP, migration entries, hugetlb entries, and `-EFAULT` from `page_mapped_in_vma()` when absent.
