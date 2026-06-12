# Research: sources/linux/arch/mips/include/asm/r4kcache.h

## Purpose
This header provides the inline cache-operation toolkit for R4000-style MIPS CPUs and close relatives. It abstracts raw cache instructions, safe exception-wrapped variants, and generated whole-cache, page, range, and node blasting routines.

## Important APIs/Data Structures
Important APIs include low-level `cache_op` and `protected_cache_op`, line helpers such as `flush_icache_line`, `flush_dcache_line`, `invalidate_dcache_line`, `flush_scache_line`, protected variants like `protected_flush_icache_line`, and the many generated `blast_*` helpers emitted by `__BUILD_BLAST_CACHE`, `__BUILD_BLAST_USER_CACHE`, `__BUILD_BLAST_CACHE_RANGE`, and `__BUILD_BLAST_CACHE_NODE`. Exported function pointers `r4k_blast_dcache` and `r4k_blast_icache` allow runtime selection.

## Control Flow
The core control flow is macro-driven. A cache op emits the correct `cache` or EVA `cachee` instruction for a supplied op code and address. Protected variants install exception table fixups that convert bad-address faults into `-EFAULT`. Higher-level blast helpers iterate over cache ways, pages, or address ranges using CPU-reported line size, way size, and way count. Some paths select CPU-specific opcodes at runtime, notably Loongson2 instruction-cache invalidation.

## Dependencies
This header depends on MIPS assembly helpers, cache op constants, CPU feature/type headers, MM node helpers, and unroll support. It expects runtime cache geometry through `current_cpu_data` and `boot_cpu_type()`.

## Integration Points
Cache-management code throughout the MIPS port can include this header for everything from single-line icache maintenance to whole-cache invalidation during boot, TLB/cache coherence, or DMA-related paths. The protected helpers are especially relevant for user-addressed or trampoline-related maintenance.

## Risks
This code is hardware-sensitive and macro-heavy. An incorrect cache op, line size, or index base can cause stale instruction/data exposure or over-invalidation. Protected variants reduce fault risk, but only for the address-fault cases they explicitly wrap.

## Test/Build Signals
Build signals include successful inline assembly expansion for the configured ISA/EVA mode. Runtime signals are coherence-oriented: executable mappings should reflect updated code, DMA buffers should not show stale data, and systems with special CPUs like Loongson2 should follow the intended opcode path.
