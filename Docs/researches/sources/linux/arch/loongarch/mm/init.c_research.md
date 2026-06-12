# Research: sources/linux/arch/loongarch/mm/init.c

## Purpose
This file contains LoongArch memory-initialization helpers: zone limits, fixmap and PKMAP page-table population, sparse vmemmap support, hotplug hooks, and early kernel page-table allocation.

## Important APIs/data structures
- `page_is_ram()`: determines whether a PFN is usable RAM and not reserved.
- `arch_zone_limits_init()`: fills zone PFN boundaries.
- `fixrange_init()`: allocates PTE pages covering a virtual range for highmem/fixmap use.
- `populate_kernel_pte()`: ensures a kernel virtual address has allocated page-table pages down to PTE level.
- `__set_fixmap()`: installs or clears a fixed mapping.
- `arch_add_memory()` / `arch_remove_memory()`: hotplug hooks.
- `vmemmap_set_pmd()`, `vmemmap_check_pmd()`, `vmemmap_populate()`: sparsemem support.
- Global page-table roots: `swapper_pg_dir`, `invalid_pg_dir`, `invalid_*_table`.

## Control flow
- Early boot code uses `arch_zone_limits_init()` and `free_initmem()`.
- On highmem builds, `fixrange_init()` walks PGD/PUD/PMD space and allocates missing PTE pages via `memblock_alloc_low()`.
- `populate_kernel_pte()` allocates missing upper-level tables for a kernel address with `memblock_alloc_or_panic()` and initializes lower-level tables.
- `__set_fixmap()` validates the index, obtains the target PTE with `populate_kernel_pte()`, then sets or clears the mapping and flushes the kernel TLB on unmap.
- Sparsemem helpers choose hugepage-backed or base-page-backed vmemmap population based on page-table depth.
- `execmem_arch_setup()` publishes the module text allocation range when `CONFIG_EXECMEM` is enabled.

## Dependencies
- Memblock, sparsemem, hotplug, and page-table infrastructure from generic MM.
- LoongArch page-table helpers from `asm/pgtable.h`, `asm/pgalloc.h`, `asm/tlb.h`.
- Fixmap enums and kernel address layout constants.

## Integration points
- Called during architecture boot memory setup and page-table initialization.
- Provides the backing storage for fixmap, PKMAP, vmemmap, and module executable mappings.
- Exports invalid page-table tables used by `mm/pgtable.c`.

## Risks
- Early allocations use memblock directly; ordering mistakes can break boot before normal allocators exist.
- `__set_fixmap()` reports but does not overwrite a non-empty PTE, so stale mappings can persist if callers reuse indices incorrectly.
- Sparsemem and hotplug behavior depend on page-table depth configuration.

## Test/build signals
- Build signals: conditional compilation for `CONFIG_HIGHMEM`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_EXECMEM`.
- Runtime signals: successful fixmap usage, PKMAP setup, memory hotplug add/remove, and module text allocation in the advertised range.
