# Research: sources/linux/arch/s390/include/asm/pgalloc.h

## Purpose
Implements s390 page-table allocation, initialization, population, and freeing helpers across the multi-level region/segment/page-table hierarchy.

## Important APIs/data structures
Key interfaces are `crst_table_alloc_noprof()`, `page_table_alloc_noprof()`, `crst_table_init()`, `crst_table_upgrade()`, `check_asce_limit()`, alloc/free helpers for `p4d`, `pud`, `pmd`, and `pgd`, `pmd_populate()`, `pte_free_defer()`, `vmem_map_init()`, `vmem_crst_alloc()`, and `base_asce_alloc()/free()`.

## Control flow
The flow is hierarchical: allocate a CRST table, initialize it with the right empty entry pattern, attach it into the parent level, and later free it via the matching destructor path. `check_asce_limit()` may upgrade the address-space level on demand before further mappings proceed.

## Dependencies
Depends on generic MM/page-table infrastructure and on the geometry/constants from `asm/pgtable.h`.

## Integration points
Used by process MM setup, dynamic address-space expansion, vmemmap/vmem initialization, and all page-fault/mapping paths that need new tables.

## Risks
Allocation and constructor/destructor pairing must match the folded/unfolded state of each level. Mistakes in CRST initialization or ASCE limit upgrades can leave malformed tables that fail much later under memory pressure or large mappings.

## Test/build signals
Signals come from stable fork/exec/mmap behavior, successful high-address mappings that trigger table upgrades, and vmem setup during boot. The header is core MM infrastructure rather than a unit-testable leaf.
