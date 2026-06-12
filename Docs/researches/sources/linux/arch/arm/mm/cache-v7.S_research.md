# Research: sources/linux/arch/arm/mm/cache-v7.S
## Purpose
This file implements the primary ARMv7-A cache-maintenance backend, covering L1 invalidation at reset/resume, whole-cache set/way flushes, coherent range operations, and DMA maintenance with multiple errata workarounds and SMP-vs-UP variants.

## Important APIs/Data Structures
- Exported functions: `v7_invalidate_l1`, `v7_flush_icache_all`, `v7_flush_dcache_louis`, `v7_flush_dcache_all`, `v7_flush_kern_cache_all`, `v7_flush_kern_cache_louis`, `v7_coherent_{kern,user}_range`, `v7_flush_kern_dcache_area`, `v7_dma_{map,unmap}_area`, `v7_dma_flush_range`.
- Internal helpers: `v7_dma_inv_range`, `v7_dma_clean_range`.
- Optional global: `icache_size` under `CONFIG_CPU_ICACHE_MISMATCH_WORKAROUND`.

## Control Flow
`v7_invalidate_l1` and `v7_flush_dcache_all` walk cache geometry from CSSELR/CCSIDR/CLIDR using nested set/way loops. Whole-cache operations combine D-cache cleaning with I-cache/BTB invalidation, using `ALT_SMP`/`ALT_UP` instruction sequences. Coherent user range aligns to D-cache lines, cleans to PoU, invalidates I-cache lines, invalidates BTB, and returns `-EFAULT` via label `9001` if the user VA is unmapped. DMA helpers choose clean, invalidate, or clean+invalidate based on direction and handle misaligned endpoints carefully.

## Dependencies
It depends on ARMv7 CP15 cache-control registers, assembler alternative macros for SMP/UP patching, unwind support, DMA direction constants, and optional errata symbols such as `CONFIG_ARM_ERRATA_643719`, `764369`, `775420`, and `814220`. It also includes the B15 RAC header for related architecture definitions.

## Integration Points
`Makefile` builds it for `CONFIG_CPU_CACHE_V7`, and the generic ARM cacheflush/DMA code calls these entry points through the CPU backend selected by `proc-v7`. `cache-b15-rac.c` also wraps `v7_flush_kern_cache_all()` for Broadcom RAC systems.

## Risks
This file touches almost every sensitive ARMv7 coherency path. Cache-geometry loops, SMP-vs-UP invalidation scope, and errata workarounds all must match the CPU exactly; mistakes can break secondary CPU startup, self-modifying code visibility, or DMA coherence. The `icache_size` workaround for heterogeneous cores also depends on correct platform configuration.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V7` plus optional errata/workaround symbols. Runtime signals include successful secondary CPU startup, stable suspend/resume, correct executable-memory coherency, and DMA correctness. The only explicit in-file fault signal is `-EFAULT` from user range operations.
