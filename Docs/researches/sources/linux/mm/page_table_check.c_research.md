# Research: sources/linux/mm/page_table_check.c

## Purpose
`page_table_check.c` tracks user-accessible page-table mappings per physical page and crashes on illegal mapping combinations. It is a hardening/debug feature that catches double writable anonymous mappings, anon/file type conflicts, stale mappings at allocation, and invalid userfaultfd write-protect flag combinations.

## Important APIs and Data Structures
- `struct page_table_check` stores atomic anonymous and file mapping counts in page extension storage.
- `page_table_check_ops` registers page extension storage and initialization.
- `__page_table_check_zero()` verifies counters are zero when pages enter allocator paths.
- `__page_table_check_pte_clear()`, `__page_table_check_pmd_clear()`, and `__page_table_check_pud_clear()` decrement counters.
- `__page_table_check_ptes_set()`, `__page_table_check_pmds_set()`, and `__page_table_check_puds_set()` clear old entries then count new mappings.

## Control Flow
An early `page_table_check=` parameter controls whether page extension storage is needed. Initialization disables `page_table_check_disabled` when active. Set paths ignore `init_mm`, validate flags, clear the old entry or range, and increment anon/file counts for user-accessible mappings. Clear paths decrement the matching anon or file counter. The zero path asserts both counters are zero for every base page in the order.

## Dependencies
The file depends on page extension iteration, static keys, page table accessors for PTE/PMD/PUD leaves, PageAnon/PageSlab state, softleaf swap-like entries, userfaultfd write-protect helpers, and pfn validity checks.

## Integration Points
Architecture and generic page-table modification helpers call the exported check functions when page table check is compiled in. The allocator calls the zero check before reusing pages. `page_table_check_disabled` is exported so low-level code can avoid overhead when inactive.

## Risks
Violations intentionally use `BUG_ON`, so detections are fatal. The logic assumes PageAnon accurately classifies mapped pages and that page_ext is available when enabled. It skips `init_mm` and invalid PFNs. Huge mappings are counted by base-page stride, making correct `nr` and stride arguments critical.

## Test/Build Signals
Build coverage depends on `CONFIG_PAGE_TABLE_CHECK`, page extension support, and leaf page-table helpers. Runtime signals are early parameter behavior, static key state, WARNs for inconsistent uffd-wp writable cached state, and BUGs on counter underflow, type conflict, slab mapping, or nonzero counters during page allocation.
