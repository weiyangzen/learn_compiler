# Research: sources/linux/arch/powerpc/mm/nohash/book3e_pgtable.c

## Purpose
Provides Book3E page-table helper implementations needed before and after slab initialization, including sparsemem vmemmap mappings, generic kernel-page mapping, and exception-vector patching.

## Important APIs and Data Structures
- Public helpers are `vmemmap_create_mapping()`, `vmemmap_remove_mapping()` (empty hotplug stub), `map_kernel_page()`, and `__patch_exception()`.
- Internal helper `early_alloc_pgtable()` allocates low-address page-table memory from memblock.
- The file manipulates kernel `pgd/p4d/pud/pmd/pte` structures directly under `init_mm`.

## Control Flow
`map_kernel_page()` chooses between normal allocator-backed page-table allocation after slab is available and memblock-backed early allocation before that point. It creates the required table levels, installs the PTE with `set_pte_at()`, and issues a write barrier so other CPUs can safely observe the mapping.

For sparsemem vmemmap, `vmemmap_create_mapping()` programs a repeated set of PTEs whose encoded size comes from `mmu_vmemmap_psize`; hot-remove currently leaves `vmemmap_remove_mapping()` empty. `__patch_exception()` rewrites the second instruction of exception vectors to branch to a new handler target.

## Dependencies
Depends on memblock, page-table allocators, TLB/DMA headers, text patching, and `mmu_decl.h`. Sparsemem support is conditional on `CONFIG_SPARSEMEM_VMEMMAP`.

## Integration Points
This file backs early `ioremap`, KASAN shadow population on Book3E64, sparsemem struct-page mapping, and exception setup for Book3E CPUs. `map_kernel_page()` is a core primitive used widely by early MM code.

## Risks
Early-vs-late page-table allocation paths must remain behaviorally equivalent. The sparsemem path encodes page size directly into PTE flags, so mismatches with `mmu_vmemmap_psize` or assumptions about not incrementing `phys` would corrupt struct-page coverage.

## Test and Build Signals
Built for `CONFIG_PPC_BOOK3E_64`. The compile-time `BUILD_BUG_ON(TASK_SIZE_USER64 > PGTABLE_RANGE)` and sparsemem guards are explicit correctness signals.
