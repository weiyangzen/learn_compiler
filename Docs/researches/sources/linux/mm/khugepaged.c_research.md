# Research: sources/linux/mm/khugepaged.c

## Purpose
`khugepaged.c` implements the background scanner and explicit collapse support for transparent huge pages at PMD order. It tracks address spaces eligible for collapse, exposes sysfs knobs, scans anonymous and file-backed ranges, allocates/charges huge folios, replaces small PTE mappings or page-cache entries with huge mappings, and supports `MADV_HUGEPAGE`, `MADV_NOHUGEPAGE`, and `MADV_COLLAPSE` behavior.

## Important APIs and Data Structures
- Scan outcomes: `enum scan_result` records why a collapse succeeded or failed.
- Global scanner state: `khugepaged_thread`, `khugepaged_mutex`, `khugepaged_mm_lock`, `khugepaged_wait`, `khugepaged_scan`, and `mm_slots_hash`.
- Tunables/counters: `khugepaged_pages_to_scan`, `khugepaged_pages_collapsed`, `khugepaged_full_scans`, sleep intervals, and `khugepaged_max_ptes_none/swap/shared`.
- Control structures: `struct collapse_control` and `struct khugepaged_scan`.
- Public APIs: `hugepage_madvise()`, `khugepaged_init()`, `khugepaged_destroy()`, `__khugepaged_enter()`, `khugepaged_enter_vma()`, `__khugepaged_exit()`, `collapse_pte_mapped_thp()`, `start_stop_khugepaged()`, `khugepaged_min_free_kbytes_update()`, `current_is_khugepaged()`, and `madvise_collapse()`.

## Control Flow
Eligible VMAs register their `mm_struct` through `khugepaged_enter_vma()` and `__khugepaged_enter()`, which allocate an `mm_slot`, insert it into the hash/list, grab the mm, and wake the scanner. `khugepaged()` repeatedly calls `khugepaged_do_scan()`, which walks registered mm slots up to `pages_to_scan`, tries to acquire `mmap_read_lock()`, iterates suitable VMAs, and calls `collapse_single_pmd()` on PMD-aligned ranges.

Anonymous collapse uses `collapse_scan_pmd()` to validate PTEs, reference counts, LRU state, NUMA node distribution, userfaultfd state, swap/none thresholds, and referenced activity. If viable, `collapse_huge_page()` allocates and charges a huge folio, revalidates the VMA/PMD, optionally swaps in pages, invalidates MMU notifiers, isolates source folios, copies data, deposits the page table, and installs a huge PMD.

File/shmem collapse uses `collapse_scan_file()` and `collapse_file()` to scan xarray page-cache entries, handle holes/swap/readahead/writeback, lock and isolate old folios, copy into a new huge folio, insert a multi-index xarray entry, retract page tables, and free old folios. Existing PTE-mapped THPs are handled by `try_collapse_pte_mapped_thp()` and `collapse_pte_mapped_thp()`.

`madvise_collapse()` creates a non-khugepaged collapse control, forces collapse over the requested range, reacquires `mmap_lock` when helpers drop it, counts successful PMDs, and maps `scan_result` values to actionable errno results.

## Dependencies
This file depends on THP policy helpers, VMA iteration, mm slot helpers, rmap, swap fault handling, userfaultfd, MMU notifiers, KSM zero-page handling, folio/page-cache xarray operations, shmem and read-only file THP support, DAX exclusion, memcg charging, LRU isolation, page-table locking/TLB flushing, tracepoints from `trace/events/huge_memory.h`, kthreads/freezer, and sysfs attributes.

## Integration Points
- VM advice paths call `hugepage_madvise()` and `madvise_collapse()`.
- THP global/order policy controls `hugepage_pmd_enabled()` and scanner start/stop behavior.
- Process lifetime uses `__khugepaged_enter()`/`__khugepaged_exit()` and `mm_slot` tracking.
- Page fault, swap, rmap, page cache, shmem, and file writeback paths interact with collapse validation and replacement.
- Sysfs exposes the `khugepaged` attribute group for tuning scan sleep, allocation sleep, scan size, collapse counters, defrag, and PTE thresholds.

## Risks
- Lock ordering is complex: the code intentionally drops/reacquires `mmap_lock`, uses PMD/PTE locks, anon-vma locks, xarray locks, i_mmap locks, and MMU notifier ranges.
- Many checks are race-prone by design and rely on later revalidation; removing rechecks can corrupt page tables or page cache.
- Userfaultfd write-protect/missing semantics are strict collapse blockers in several paths.
- File-backed collapse must handle dirty/writeback pages, writable opens, truncate/hole-punch races, and xarray retry entries.
- NUMA node-load abort and allocation sleep logic affect latency and collapse success under fragmentation.

## Test/Build Signals
- Build with `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SYSFS`, `CONFIG_SHMEM`, `CONFIG_READ_ONLY_THP_FOR_FS`, `CONFIG_NUMA`, userfaultfd, swap, memcg, and MMU notifier users.
- Runtime signals include huge-memory tracepoints, `pages_collapsed`, `full_scans`, sysfs tunable behavior, and `MADV_COLLAPSE` errno mapping.
- Tests should cover anon collapse, shmem/file collapse, PTE-mapped THP retraction, userfaultfd blockers, swap/none/shared thresholds, dirty file writeback retry, mm exit races, and scanner start/stop behavior.
