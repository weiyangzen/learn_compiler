# Research: sources/linux/arch/arm/mm/cache-v6.S
## Purpose
This file provides the ARMv6 cache-maintenance backend, including I-cache invalidation, D-cache clean/invalidate operations, user-range coherency handling with fault recovery, and DMA cache maintenance helpers.

## Important APIs/Data Structures
- Exported operations: `v6_flush_icache_all`, `v6_flush_kern_cache_all`, `v6_flush_user_cache_all`, `v6_flush_user_cache_range`, `v6_coherent_{kern,user}_range`, `v6_flush_kern_dcache_area`, `v6_dma_{map,unmap}_area`, `v6_dma_flush_range`.
- Internal helpers: `v6_dma_inv_range`, `v6_dma_clean_range`.
- Fault label: `9001` returns `-EFAULT` from user coherent-range operations.
- Constants: `CACHE_LINE_SIZE`, `D_CACHE_LINE_SIZE`, `HARVARD_CACHE`.

## Control Flow
The file defines full-cache operations, then range-based coherency and DMA helpers that align addresses and walk line by line using the proper CP15 opcode for Harvard or unified caches. `v6_flush_icache_all` contains a special multi-invalidate/NOP sequence for erratum 411920. `v6_coherent_user_range` and related user-access paths wrap maintenance opcodes with `USER(...)` fault annotations so an unmapped user VA returns `-EFAULT` instead of crashing the kernel.

## Dependencies
It depends on ARMv6 assembler helpers, unwind metadata support, DMA direction constants, and optional errata symbols such as `CONFIG_ARM_ERRATA_411920`. The `USER` macro and unwind annotations come from the ARM assembler support layer.

## Integration Points
`Makefile` builds it for `CONFIG_CPU_CACHE_V6`. It plugs into the generic ARM cacheflush and DMA mapping paths for ARMv6 and ARMv6K CPU backends.

## Risks
Correct handling of user-range faults is subtle because the code executes cache ops on potentially unmapped addresses. Errata-sensitive I-cache invalidation is another risk area; omitting the workaround on affected cores can leave stale instructions visible.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V6` with optional erratum config. Runtime signals include successful cache maintenance over executable mappings, correct `-EFAULT` returns from coherent user range when unmapped, and reliable DMA visibility. No direct self-test exists in the file.
