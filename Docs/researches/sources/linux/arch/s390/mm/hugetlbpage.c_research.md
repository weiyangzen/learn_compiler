# Research: sources/linux/arch/s390/mm/hugetlbpage.c

## Purpose
Implements s390 HugeTLB page-table encoding and allocation helpers, translating between normal PTE-style software state and large PMD/PUD hardware entries.

## Important APIs/Data Structures
- Conversion helpers `__pte_to_rste()` and `__rste_to_pte()` map between s390 PTE software bits and region/segment-table large-entry encodings.
- Mapping APIs: `__set_huge_pte_at()`, `set_huge_pte_at()`, `huge_ptep_get()`, `__huge_ptep_get_and_clear()`.
- Allocation/lookup helpers: `huge_pte_alloc()` and `huge_pte_offset()`.
- Capability queries: `arch_hugetlb_valid_size()` and `arch_hugetlb_cma_order()`.

## Control Flow
When a hugepage mapping is installed, the code converts the logical PTE into the corresponding large-entry representation and sets the correct table type/large bit depending on whether the mapping lives at PMD or PUD level. Reads and clears perform the inverse conversion so the generic HugeTLB layer sees consistent `pte_t` semantics. Allocation walks down from `pgd` and creates the required upper-level tables until it reaches the level matching the requested hugepage size.

## Dependencies
- Generic HugeTLB/MM interfaces and s390 page-table allocation helpers.
- Facility checks `cpu_has_edat1()` and `cpu_has_edat2()` determine which hugepage sizes are legal.
- Swap-entry conversion helpers bridge nonpresent huge mappings to the generic swap subsystem.

## Integration Points
- Serves the generic HugeTLB subsystem as the s390 arch backend.
- Shares table allocators with normal page-table code in `pgalloc.c`.
- Capability helpers influence CMA sizing for hugepage allocation.

## Risks
- The bit-translation tables are architecture-dense and easy to break when page-bit definitions evolve.
- The code assumes only PMD-sized and PUD-sized hugepages corresponding to EDAT1/EDAT2 support.
- Large-entry clearing must use the correct direct exchange primitive for the underlying table level.

## Test/Build Signals
- Feature-dependent size checks are explicit in `arch_hugetlb_valid_size()`.
- `CONFIG_MEM_SOFT_DIRTY` alters the encoding paths, so soft-dirty builds exercise extra state translation.
- No local tests are present; correctness is inferred from HugeTLB mapping/unmapping behavior.
