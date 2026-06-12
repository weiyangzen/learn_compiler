# Research: sources/linux/include/linux/hugetlb.h

## Purpose
This header is the central HugeTLB interface for reserved, explicitly managed huge pages. It defines reservation maps, subpools, hugetlbfs structures, hstate sizing, hugetlb page flags, page table walking and locking helpers, fault and unmap entry points, migration/memory-failure hooks, CMA boot allocation hooks, and disabled-configuration stubs.

## Important APIs/Data Structures
`struct hugepage_subpool` tracks min/max page accounting for hugetlbfs subpools. `struct resv_map` and `struct file_region` model reservation intervals and, when enabled, cgroup reservation charge metadata. `struct hugetlb_vma_lock` protects shared PMD page-table sharing. `struct hstate` describes one huge page size, including order, mask, global and per-node counts, free lists, surplus, and demotion order. `struct hugetlbfs_sb_info` and `struct hugetlbfs_inode_info` connect hugetlbfs superblocks and inodes to hstates and reservation maps. APIs cover reservation (`hugetlb_reserve_pages()`), faults (`hugetlb_fault()`), mapping (`huge_pte_alloc()`, `hugetlb_walk()`), unmap/copy/move, page allocation, bootmem allocation, subpool lookup, and accounting.

## Control Flow
When HugeTLB is enabled, VM operations identify hugetlb VMAs, reserve ranges in `resv_map`, allocate folios from an `hstate`, add them to page cache, then install huge PTEs under locks selected by `huge_pte_lockptr()`. `hugetlb_walk()` wraps `huge_pte_offset()` and, with lockdep and PMD sharing, warns if neither the VMA lock nor mapping `i_mmap_rwsem` is held. Unmap paths call `hugetlb_zap_begin()` and `hugetlb_zap_end()` only for hugetlb VMAs. Disabled builds provide stubs, with some impossible paths deliberately using `BUG()`.

## Dependencies
The file depends on core mm, page table, fs, cgroup, userfaultfd, node mask, and architecture hugetlb hooks. Important config branches include `CONFIG_HUGETLB_PAGE`, `CONFIG_HUGETLBFS`, `CONFIG_CGROUP_HUGETLB`, `CONFIG_USERFAULTFD`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION`, `CONFIG_CMA`, `CONFIG_HUGETLB_PMD_PAGE_TABLE_SHARING`, `CONFIG_LOCKDEP`, and `CONFIG_NUMA`.

## Integration Points
It integrates with hugetlbfs, SysV shm style accounting, page fault handling, memory hotplug, hwpoison recovery, migration, mempolicy, CMA reservation, NUMA node registration, userfaultfd missing-page fill, and architecture-specific huge PTE operations.

## Risks
The highest-risk area is page-table walking under PMD sharing: a shared page-table page can disappear unless the documented locks are held. Reservation interval accounting must pair charges and uncharges across private and shared mappings. Hstate order and mask calculations affect allocation, page cache indices, and TLB flushing. Disabled stubs can hide missing config coverage until a BUG path is reached.

## Test/Build Signals
Useful build signals include HugeTLB enabled/disabled, hugetlbfs enabled/disabled, cgroup reservation accounting, userfaultfd, memory failure, CMA, PMD sharing, and multiple architecture page-table levels. Runtime signals include hugetlb meminfo totals, per-node reports, reservation leak checks, userfaultfd hugetlb tests, migration/offline tests, hwpoison tests, and lockdep warnings from `hugetlb_walk()`.
