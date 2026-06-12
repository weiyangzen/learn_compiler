# Research: sources/linux/arch/powerpc/include/asm/book3s/64/radix-64k.h

## Purpose
Defines radix page-table geometry for PPC64 kernels using 64K base pages. It is the 64K counterpart to `radix-4k.h` with a smaller PTE index and different fragment sizing.

## Important APIs/Data Structures
Important macros are the `RADIX_*INDEX_SIZE` constants and the matching `RADIX_PTE_FRAG_SIZE_SHIFT/NR` and `RADIX_PMD_FRAG_SIZE_SHIFT/NR` values. The comments document the 13/9/9/5 tree shape and 256-byte PTE fragments.

## Control Flow
No runtime logic is present; the header supplies constants that determine how many entries each radix level contains and how page-table fragments are packed on 64K-page kernels.

## Dependencies
Depends on the broader radix pgtable code choosing this header when `CONFIG_PPC_64K_PAGES` is active. Consumers assume the constants align with the ISA and allocation routines.

## Integration Points
Feeds radix page-table size, fragment allocation, and address-shift calculations used throughout the PPC64 radix MM implementation.

## Risks
Wrong constants here would silently skew table walks or fragment allocation. The mismatch between 64K base pages and 2MB/1GB upper mappings makes review of derived shifts especially important.

## Test/Build Signals
Build signal is successful radix-mode compilation on 64K-page configs. Runtime confidence comes from stable mapping and page-table allocation behavior on 64K radix systems.
