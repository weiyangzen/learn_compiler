# Research: sources/linux/arch/powerpc/mm/kasan/init_book3e_64.c

## Purpose
Implements KASAN initialization for 64-bit Book3E PowerPC, including cloning of early page-table templates and replacement of the universal zero shadow with real per-physical-memory shadow mappings.

## Important APIs and Data Structures
- Entry points are `kasan_early_init()`, `kasan_init()`, and `kasan_late_init()`.
- Helpers `kasan_pud_table()`, `kasan_pmd_table()`, `kasan_pte_table()`, and `kasan_map_kernel_page()` detect whether page-table levels still point at shared early-shadow tables and clone them lazily.
- Shadow backing is allocated by `kasan_init_phys_region()`.

## Control Flow
Early init builds a complete page-table hierarchy that maps the entire shadow to `kasan_early_shadow_page`. Full init then iterates memblock ranges, allocates per-range shadow backing, clones early page tables on demand while descending toward the target PTE, installs real mappings, optionally removes zero shadow over vmalloc, remaps the zero-shadow page read-only, flushes the TLB, clears the zero page, and enables generic KASAN diagnostics.

## Dependencies
Depends on memblock, page-table allocation primitives, `set_memory`-style page protections, and generic KASAN infrastructure. The detection helpers rely on linear-map aliases of the early shadow tables.

## Integration Points
This is the Book3E64 KASAN backend selected by the local `Makefile`. It interfaces directly with the initial `init_mm` page tables before normal allocators and vmalloc KASAN support are fully live.

## Risks
Page-table cloning must preserve existing shared early-shadow coverage while carving out real regions; a wrong clone test or allocation size would corrupt `init_mm`. Because the file rewrites live kernel shadow mappings very early, ordering and final TLB flushes are critical.

## Test and Build Signals
Built only on `CONFIG_PPC_BOOK3E_64`. The explicit empty `kasan_late_init()` signals that all essential setup is completed in early/full init rather than deferred.
