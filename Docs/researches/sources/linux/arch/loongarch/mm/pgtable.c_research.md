# Research: sources/linux/arch/loongarch/mm/pgtable.c

## Purpose
This file initializes and allocates LoongArch page-table structures, including default invalid-table fanout, kernel PTE initialization, and highmem/fixmap page-table setup.

## Important APIs/data structures
- `pgd_alloc(struct mm_struct *mm)`.
- `pgd_init()`, `pud_init()`, `pmd_init()`, `kernel_pte_init()`.
- `set_pmd_at(...)`.
- `pagetable_init()`.
- Helpers `dmw_virt_to_page()` and `tlb_virt_to_page()`.
- Uses global invalid tables from `mm/init.c`.

## Control flow
- `pgd_alloc()` allocates a PGD, initializes all entries to invalid tables, then copies the kernel half from `init_mm`.
- `pgd_init()`, `pud_init()`, and `pmd_init()` fill every slot with the next-level invalid table pointer appropriate for the current folding configuration.
- `kernel_pte_init()` fills PTE pages with `_PAGE_GLOBAL`.
- `set_pmd_at()` writes the PMD and flushes the full TLB immediately.
- `pagetable_init()` initializes `swapper_pg_dir`, `invalid_pg_dir`, and invalid lower-level tables, then under `CONFIG_HIGHMEM` calls `fixrange_init()` for PKMAP and fixed mappings and stores `pkmap_page_table`.

## Dependencies
- Page-table allocation helpers from `asm/pgalloc.h`.
- TLB flush helpers and highmem fixmap support.
- Address-to-page helpers like `phys_to_page()` and `virt_to_kpte()`.

## Integration points
- Core MM uses these routines whenever new address spaces are created or early kernel page tables are built.
- `pkmap_page_table` is published for generic highmem code.
- The invalid table hierarchy underpins page-table walker assumptions elsewhere in the port.

## Risks
- The invalid-table fill strategy depends on folding configuration macros; inconsistencies would break page-table walks globally.
- `set_pmd_at()` flushes all TLB entries, which is simple but expensive.
- `kernel_pte_init()` seeds entries with `_PAGE_GLOBAL` rather than zero, so callers must understand the port’s invalid-PTE convention.

## Test/build signals
- Build signals: exports of `pgd_alloc`, `pgd_init`, `pmd_init`, `pud_init`.
- Runtime signals: process address-space creation, PKMAP operation, and stable kernel half of user PGDs.
