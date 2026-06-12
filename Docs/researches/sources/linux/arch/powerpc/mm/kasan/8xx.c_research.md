# Research: sources/linux/arch/powerpc/mm/kasan/8xx.c

## Purpose
Implements 8xx-specific KASAN shadow population, taking advantage of large page encodings where alignment permits and falling back to ordinary page-table setup otherwise.

## Important APIs and Data Structures
- Main entry point is `kasan_init_region()`.
- Helper `kasan_init_shadow_8M()` populates PMD/PTE structures so shadow memory can be mapped with 8M huge encodings over aligned regions.
- Uses KASAN early shadow tables and ordinary PTE building helpers from `<asm/pgalloc.h>`.

## Control Flow
The function allocates one shadow backing block, then, if the shadow start is 8M-aligned, pre-populates the aligned prefix using huge PMD/PTE entries. Any tail region falls back to the generic 32-bit shadow-page-table initialization and per-page PTE programming, with 512K huge PTEs used when possible before the final TLB flush.

## Dependencies
Depends on generic KASAN helpers, memblock allocation, hugetlb page encodings, and page-table construction routines.

## Integration Points
Selected from the KASAN `Makefile` only on `CONFIG_PPC_8xx`, overriding the weak generic 32-bit region initializer with an MMU-specific optimized implementation.

## Risks
The mixed hugepage and per-page mapping logic depends on alignment and exact shadow geometry. Errors would not just degrade performance; they could leave pieces of shadow memory unmapped or mapped with the wrong hugepage attribute.

## Test and Build Signals
Built only when `CONFIG_PPC_8xx` is enabled via the local `Makefile`. Successful boot with KASAN on 8xx hardware is the main integration signal.
