# Research: sources/linux/arch/x86/mm/mm_internal.h

## Purpose
Declares the small internal interface shared across x86 MM implementation files for low-page allocation, early ioremap page-table setup, direct-map mutation, cache-mode updates, and optional NUMA initialization.

## Important APIs/data structures
- `alloc_low_pages()` / inline `alloc_low_page()`: boot/runtime low-memory page allocation used for page tables.
- `early_ioremap_page_table_range_init()`: 32-bit helper to build fixmap/early-ioremap page tables.
- `kernel_physical_mapping_init()` and `kernel_physical_mapping_change()`: architecture-specific direct-map constructors/mutators.
- Shared state declarations: `after_bootmem`, `tlb_single_page_flush_ceiling`.
- `update_cache_mode_entry()`: PAT/cache-mode table maintenance.
- Optional `x86_numa_init()` declaration under `CONFIG_NUMA`.

## Control flow
This header does not implement logic. It exposes function prototypes that let `init.c`, `init_32.c`, `init_64.c`, `ioremap.c`, `kaslr.c`, and `mem_encrypt_amd.c` call each other without exporting these interfaces more broadly.

## Dependencies
- Relies on x86 MM type definitions (`pgprot_t`, page-cache enums) from included translation units.
- NUMA declaration is conditional on `CONFIG_NUMA`.

## Integration points
- Central private contract for the x86 MM directory.
- Particularly important for shared code in `init.c` that delegates direct-map work to arch-specific implementations.

## Risks
- Small header, but signature drift here would break cross-file coordination in early boot and memory hotplug paths.

## Test/build signals
- Primary signal is successful compilation and linkage of the x86 MM subsystem across 32-bit and 64-bit builds.
