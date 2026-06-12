# Research: sources/linux/arch/powerpc/mm/kasan/init_book3s_64.c

## Purpose
Implements KASAN initialization for 64-bit Book3S systems, with support only for radix MMU and a carefully shaped shadow layout over physical memory, vmalloc holes, and iomap/vmemmap regions.

## Important APIs and Data Structures
- Entry points are `kasan_init()`, `kasan_early_init()`, and `kasan_late_init()`.
- Helper `kasan_init_phys_region()` allocates and maps real shadow pages for each physical-memory range using `map_kernel_page()`.
- Uses early shadow tables/pages such as `kasan_early_shadow_page`, `kasan_early_shadow_pte`, `kasan_early_shadow_pmd`, and `kasan_early_shadow_pud`.

## Control Flow
`kasan_init()` first refuses to enable KASAN when radix is not active. It then maps real shadow backing for all physical memblocks, builds a zero-shadow hierarchy, overlays the early shadow across the iomap/vmemmap shadow region, remaps the zero page read-only, wipes it with `memset`, and finally enables generic KASAN reporting.

Unlike the 32-bit or Book3E64 variants, `kasan_early_init()` and `kasan_late_init()` are empty because ppc64 Book3S turns on VM late and uses a simpler full-init handoff under radix.

## Dependencies
Depends on generic KASAN infrastructure, memblock, Book3S radix helpers, and ordinary kernel page mapping through `map_kernel_page()`.

## Integration Points
Selected on `CONFIG_PPC_BOOK3S_64`, this file is the architecture-specific KASAN backend for ppc64 radix kernels. It fits into the early MM initialization sequence after radix page tables are available.

## Risks
The code explicitly assumes radix; enabling it under hash MMU would be invalid. Its shadow layout comments also reflect a specific virtual map shape, so any future change to Book3S64 radix layout would require matching KASAN shadow adjustments.

## Test and Build Signals
Build selection is `CONFIG_PPC_BOOK3S_64`. A warning is emitted at runtime if radix is unavailable, and the file contains no late hooks beyond generic KASAN enablement.
