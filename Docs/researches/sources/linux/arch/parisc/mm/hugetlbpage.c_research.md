# Research: sources/linux/arch/parisc/mm/hugetlbpage.c

## Purpose
Provides PARISC hugepage PTE allocation, lookup, update, and TLB purge helpers for hugetlb mappings.

## Important APIs/Data Structures
Exported routines: `huge_pte_alloc()`, `huge_pte_offset()`, `set_huge_pte_at()`, `huge_ptep_get_and_clear()`, `huge_ptep_set_wrprotect()`, and `huge_ptep_set_access_flags()`.
Important internal helper: `purge_tlb_entries_huge()` and private writer `__set_huge_pte_at()`.
Key data structures: `pgd_t`/`p4d_t`/`pud_t`/`pmd_t`/`pte_t`, `struct mm_struct`, and `struct vm_area_struct`.

## Control Flow
The allocation and lookup helpers align the address to `HPAGE_MASK` and walk the page-table hierarchy, allocating missing upper levels only in the allocation path. Writes to a huge PTE are expanded into a loop over all base-page PTE slots that make up the Linux hugepage, incrementing both the virtual sub-PTE pointer and the physical address encoding.
After any huge mapping update, the code purges the affected huge TLB coverage by iterating over the hardware hugepage encoding granularity.

## Dependencies
Direct includes: hugetlb, pagemap, sysctl, and multiple PARISC MM/TLB headers.
The code depends on architecture constants such as `HPAGE_SHIFT`, `REAL_HPAGE_SHIFT`, `_HUGE_PAGE_SIZE_ENCODING_DEFAULT`, and `HUGETLB_PAGE_ORDER`.

## Integration Points
These functions are the PARISC hooks that the generic hugetlb core calls for page-table management and permission updates. They must remain consistent with PARISC TLB purge semantics and with the base-page encoding used in the architecture’s PTE format.

## Risks
The implementation synthesizes Linux hugepages from multiple physical hugepage/TLB units, so mismatches between `HPAGE_SHIFT` and `REAL_HPAGE_SHIFT` would break address coverage. The writer also assumes callers hold the architecture TLB lock when required.

## Test/Build Signals
Build signal: object is only linked when `CONFIG_HUGETLB_PAGE` is enabled and compiles against the hugetlb core APIs.
Behavioral signals: successful hugepage mapping creation, protection changes, unmapping, and absence of stale TLB entries after hugepage updates.
