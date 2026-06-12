# Research: sources/linux/arch/arm/mm/cache-v7m.S
## Purpose
This file implements the ARMv7-M cache-maintenance backend using the Cortex-M system-control block’s memory-mapped cache registers instead of CP15.

## Important APIs/Data Structures
- Memory-mapped operation macros: `v7m_cache_read`, `v7m_cacheop`, `dcisw`, `dccisw`, `dccimvac`, `dcimvac`, `dccmvau`, `dccmvac`, `icimvau`, `invalidate_icache`, `invalidate_bp`.
- Exported functions: `v7m_invalidate_l1`, `v7m_flush_icache_all`, `v7m_flush_dcache_all`, `v7m_flush_kern_cache_all`, `v7m_coherent_{kern,user}_range`, `v7m_flush_kern_dcache_area`, `v7m_dma_{map,unmap}_area`, `v7m_dma_flush_range`.

## Control Flow
Like the ARMv7-A backend, this file derives cache geometry from CLIDR/CCSIDR and performs set/way iteration for full D-cache operations, but it writes the SCB cache-maintenance registers through MMIO macros. Coherent range operations clean D-cache to PoU, invalidate I-cache by MVA, invalidate branch prediction state, and serialize with DSB/ISB. DMA helpers pick invalidate, clean, or clean+invalidate based on transfer direction and handle unaligned endpoints using the MVA operations appropriate to Cortex-M.

## Dependencies
It depends on `<asm/v7m.h>` register base/offset definitions, generic assembler/proc macros, unwind support, and the same DMA direction conventions as other cache backends. It uses memory-mapped SCB registers instead of CP15.

## Integration Points
`Makefile` builds it for `CONFIG_CPU_CACHE_V7M`, selected by `CPU_V7M`. It works alongside `cache-nop.S` because the V7M CPU type also selects a no-op generic cache backend in Kconfig, but this file provides the actual Cortex-M cache operations for systems that implement caches.

## Risks
The MMIO-based cache-op macros clobber temporary registers in ways the file must manually compensate for, as shown by restoring `r3` after `dccimvacne`. Because Cortex-M cache support varies widely across SoCs, incorrect assumptions about implemented registers or line sizes would cause maintenance faults or stale data.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V7M`. Runtime signals include successful cache maintenance on Cortex-M systems with caches, correct branch predictor invalidation after code generation, and DMA coherence. There are no self-tests in the file.
