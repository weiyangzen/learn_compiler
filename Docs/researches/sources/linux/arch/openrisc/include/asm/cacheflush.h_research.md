# Research: sources/linux/arch/openrisc/include/asm/cacheflush.h

## Purpose
This header provides cache-maintenance hooks for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `local_dcache_range_flush`, `flush_dcache_folio`, `flush_dcache_page`.
- Important macros and constants include `__ASM_CACHEFLUSH_H`, `dcache_page_flush`, `icache_page_inv`, `local_dcache_block_flush`, `local_dcache_block_inv`, `local_icache_block_inv`.
- The file is built around dependencies from `<linux/mm.h>`, `<asm-generic/cacheflush.h>`.

## Control Flow
- The source is organized around `local_dcache_range_flush`, `flush_dcache_folio`, `flush_dcache_page`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/mm.h>`, `<asm-generic/cacheflush.h>`.
- Cross-file linkage is visible through declarations such as `local_dcache_page_flush`, `local_icache_page_inv`, `local_dcache_range_flush`, `local_dcache_range_inv`, `local_icache_range_inv`, `smp_icache_page_inv`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_SMP`, `CONFIG_DCACHE_WRITETHROUGH`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- Its definitions shape OpenRISC memory-management code and must align with the rest of the page, MMU, and fixmap headers in this same include subtree.

## Risks
- This file influences page tables, TLB state, fault handling, or user-memory access, so mistakes can cause hard-to-debug crashes, silent corruption, or security boundary failures.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_SMP`, `CONFIG_DCACHE_WRITETHROUGH`.
- Link-time visibility of routines like `local_dcache_range_flush`, `flush_dcache_folio`, `flush_dcache_page` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
