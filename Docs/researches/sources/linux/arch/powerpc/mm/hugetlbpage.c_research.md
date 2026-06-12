# Research: sources/linux/arch/powerpc/mm/hugetlbpage.c

## Purpose
Supplies PowerPC-specific hugetlb page-table allocation, supported-size discovery, and hugepage boot-memory setup. It is the architecture support layer that connects generic hugetlb code to PowerPC MMU page-size capabilities.

## Important APIs and Data Structures
- Public helpers include `huge_pte_offset()`, `huge_pte_alloc()`, `alloc_bootmem_huge_page()`, `arch_hugetlb_valid_size()`, and `arch_hugetlb_cma_order()`.
- Book3S64-only boot tracking uses `gpage_freearray`, `nr_gpages`, and `pseries_add_gpage()` / `pseries_alloc_bootmem_huge_page()`.
- Size logic relies on `mmu_psize_defs[]`, `check_and_get_huge_psize()`, and hugetlb `struct hstate`.

## Control Flow
Page-table allocation aligns the target address, walks/allocates high-level page tables, and returns the appropriate level (`p4d`, `pud`, `pmd`, or contiguous PTE backing) depending on hugepage size and architecture quirks such as 8xx contiguous-PTE hugepages. Boot-time initialization scans all MMU page sizes, validates them, and registers matching hugetlb hstates unless disabled or unsupported by the current firmware/MMU mode.

On pSeries hash guests, gigantic boot hugepages are collected from the device tree before the normal hugepage boot list exists and later served from `gpage_freearray`. CMA-order selection also varies depending on radix vs non-radix and firmware capabilities.

## Dependencies
Depends on generic hugetlb APIs, page-table allocators, OF/memblock support, firmware feature checks, and PowerPC page-size definitions. Book3S64 logic further depends on `radix_enabled()` and LPAR feature detection.

## Integration Points
Generic hugetlb code calls into these helpers for page-table lookup/allocation and boot hugepage provisioning. The file also participates in early page-size registration through `arch_initcall(hugetlbpage_init)`.

## Risks
PowerPC supports multiple hugepage geometries and several architecture exceptions, so incorrect size validation or level selection can misencode huge mappings. Early boot gigantic-page tracking is also bounded by a fixed array and assumes firmware-provided addresses remain valid until bootmem handoff.

## Test and Build Signals
`arch_initcall(hugetlbpage_init)` is the primary build/runtime signal. Book3S64-specific behavior depends on `CONFIG_PPC_BOOK3S_64`, firmware flags, and `CONFIG_HUGETLB_PAGE_SIZE_VARIABLE`.
