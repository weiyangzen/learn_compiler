# Research: sources/linux/arch/powerpc/mm/pgtable_32.c

## Purpose
- Implements 32-bit PowerPC page-table setup and kernel mapping routines, especially early boot mapping, RAM map-in, and late strict-RWX transitions.
- Provides the 32-bit backend for early fixmap/early ioremap plumbing before normal slab-backed page-table allocation is available.

## Important APIs/Data Structures
- `early_ioremap_init()`, `early_alloc_pgtable()`, and `early_pte_alloc_kernel()` build the early fixmap page-table scaffolding.
- `map_kernel_page()` and `mapin_ram()` map physical RAM into the kernel virtual address space.
- `mark_initmem_nx()` and `mark_rodata_ro()` switch init text and kernel text/rodata permissions after boot.

## Control Flow
- Boot seeds a page-aligned `early_fixmap_pagetable`, wires PMD entries for the fixmap range, and then enables generic early-ioremap support.
- Kernel page mapping uses either slab-backed `pte_alloc_kernel()` or early memblock allocation, then installs leaf PTEs with `set_pte_at()`.
- Later hardening phases either defer to MMU-specific block-mapping helpers or use `set_memory_*()` to make init text NX and kernel text/rodata read-only.

## Dependencies
- Depends on memblock, fixmap, early ioremap, and the shared page-attribute backend in `pageattr.c`.
- Uses MMU helper hooks such as `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, and `mmu_mark_rodata_ro()`.

## Integration Points
- Feeds the rest of the 32-bit PowerPC boot path by creating the initial kernel page tables and identity-like RAM mappings.
- Strict kernel RWX policy on 32-bit systems passes through the functions in this file.

## Risks
- Early boot has two allocator modes with different assumptions; mistakes in the transition from memblock to slab-backed page-table allocation would be hard to diagnose.
- Whether text/rodata protection can be done with block mappings versus page mappings depends on platform MMU details, so the file contains multiple fallback paths.
- The mapping loops are page-by-page and can be expensive on large lowmem systems, though they only run at boot.

## Test/Build Signals
- The file is active only on 32-bit PowerPC builds and participates in strict-RWX boot hardening when configured.
- Failure in `mark_initmem_nx()` or `mark_rodata_ro()` is fatal and triggers a panic, which is an explicit runtime signal.
- Practical validation comes from successful boot, early ioremap availability, and expected text/rodata permissions after init.
