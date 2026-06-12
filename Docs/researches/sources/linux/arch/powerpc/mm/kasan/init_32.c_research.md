# Research: sources/linux/arch/powerpc/mm/kasan/init_32.c

## Purpose
Provides the baseline 32-bit PowerPC KASAN bootstrap logic: early shadow population, conversion from temporary zero-shadow mappings to real backing pages, and final enablement of generic KASAN reporting.

## Important APIs and Data Structures
- Entry points are `kasan_early_init()`, `kasan_mmu_init()`, `kasan_init()`, `kasan_late_init()`, and weak `kasan_init_region()`.
- Key helpers are `kasan_init_shadow_page_tables()`, `kasan_update_early_region()`, `kasan_remap_early_shadow_ro()`, and `kasan_unmap_early_shadow_vmalloc()`.
- The implementation manipulates early shadow pages/tables such as `kasan_early_shadow_page` and `kasan_early_shadow_pte`.

## Control Flow
`kasan_early_init()` initially maps the entire shadow with the shared early zero page through PMD entries. Later, `kasan_mmu_init()` may prebuild shadow page tables on HPTE-table systems, and `kasan_init()` walks memblock ranges, allocates real shadow backing through `kasan_init_region()`, optionally prepares vmalloc shadow tables, remaps the early zero page read-only, wipes it, and enables generic KASAN diagnostics.

`kasan_late_init()` finally unmaps vmalloc/module shadow ranges from the early zero page so on-demand vmalloc shadow management can take over. Architecture-specific files may override the weak region initializer to optimize physical mapping.

## Dependencies
Depends on generic KASAN core APIs, memblock, task initialization, page-table allocators, and PowerPC MMU feature checks from `mmu_decl.h`.

## Integration Points
This file is the common 32-bit foundation used by both default and specialized implementations in `8xx.c` and `book3s_32.c`. It is called from `MMU_init()` and later from common memory initialization.

## Risks
The transition from global early zero-shadow mappings to real shadow pages is delicate; stale early mappings would hide bugs or corrupt unrelated memory. VMALLOC support also depends on correctly unmapping the early alias so later on-demand shadow allocation can function.

## Test and Build Signals
Built on all `CONFIG_PPC32` KASAN configurations. The explicit `DISABLE_BRANCH_PROFILING` marker and late `kasan_init_generic()` handoff are strong signals that this code runs before normal instrumentation is safe.
