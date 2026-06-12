# Research: sources/linux/arch/riscv/mm/hugetlbpage.c

## Purpose
Implements RISC-V hugetlb helpers, including Svnapot contiguous-PTE huge mappings in addition to PMD/PUD-sized huge pages.

## Important APIs/data structures
- Huge PTE helpers: `huge_pte_alloc()`, `huge_pte_offset()`, `set_huge_pte_at()`, `huge_ptep_*()`, `huge_pte_clear()`.
- NAPOT-specific helpers such as `huge_ptep_get()`, `arch_make_huge_pte()`, `num_contig_ptes_from_size()`, and `is_napot_size()`.
- Init hooks `napot_hugetlbpages_init()` and `gigantic_pages_init()`.

## Control flow
- Allocation/lookup walks page-table levels and either returns PUD/PMD-backed huge entries or finds/allocates NAPOT huge PTE ranges.
- For NAPOT mappings, update paths follow a break-before-make style: clear the contiguous PTE group, flush TLBs, then rewrite each entry.
- Access-flag and wrprotect operations merge dirty/young state across the contiguous PTE set before reinstalling the mapping.
- Init hooks register supported hugetlb sizes based on Svnapot and gigantic-page configuration.

## Dependencies
- Generic hugetlb APIs, RISC-V page-table helpers, Svnapot feature detection, and TLB flush helpers.

## Integration points
- Serves the generic hugetlb subsystem for size validation, migration support, and page-table manipulation.

## Risks
- NAPOT handling is more complex than normal huge pages and depends on coordinated invalidation of every constituent 4 KiB PTE.
- Valid-size logic is architecture ABI: if it drifts from real supported mappings, userspace hugetlb expectations break.

## Test/build signals
- Build/runtime variation depends on `CONFIG_RISCV_ISA_SVNAPOT`, `CONFIG_64BIT`, and `CONFIG_CONTIG_ALLOC`.
- Runtime signal is correct creation, permission updates, and teardown of PMD/PUD/NAPOT hugetlb mappings.
