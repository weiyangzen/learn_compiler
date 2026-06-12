# Research: sources/linux/arch/mips/mm/pgtable-32.c

## Purpose
Provides 32-bit MIPS page-table bootstrap helpers. It initializes top-level page directory slots and sets up the early kernel page-table layout for fixed mappings and optional permanent kmap space.

## Important APIs/data structures
- `pgd_init(void *addr)` fills `USER_PTRS_PER_PGD` entries with `invalid_pte_table`.
- `set_pmd_at(...)` is a transparent hugepage hook that directly stores a `pmd_t`.
- `pagetable_init(void)` prepares `swapper_pg_dir`, calls `fixrange_init()`, and sets `pkmap_page_table` under `CONFIG_HIGHMEM`.
- Uses `swapper_pg_dir`, `invalid_pte_table`, `pkmap_page_table`, and fixmap/highmem address macros.

## Control flow
`pagetable_init()` initializes both user and kernel halves of the swapper PGD, computes the fixed-map virtual range, and delegates lower-level table creation to `fixrange_init()`. When highmem is enabled it also prepares the PKMAP region, walks the paging hierarchy to the PTE level, and stores the resulting kernel PTE base in `pkmap_page_table`.

## Dependencies
Depends on Linux MM headers plus MIPS-specific `fixmap`, `pgalloc`, and `tlbflush` interfaces. Highmem paths depend on folded page-table helpers such as `p4d_offset()` and `pte_offset_kernel()`.

## Integration points
Runs during early MM setup and complements `pgd_alloc()` from `pgtable.c`. The fixed-map and pkmap regions it creates are later consumed by fixmap users, kmap/highmem code, and TLB refill logic that assumes the bootstrap tables exist.

## Risks
The file hardcodes invalid-table fanout and assumes the boot-time hierarchy shape matches the configured 32-bit paging model. Errors here would corrupt global kernel mappings very early and are difficult to recover from.

## Test/build signals
Build-time behavior is gated by `CONFIG_TRANSPARENT_HUGEPAGE` and `CONFIG_HIGHMEM`. The presence of `__init`, fixmap setup, and `pkmap_page_table` assignment are strong signals this is exercised during boot rather than by standalone unit tests.
