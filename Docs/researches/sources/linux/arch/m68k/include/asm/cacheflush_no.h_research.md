# Research: sources/linux/arch/m68k/include/asm/cacheflush_no.h

## Purpose
This header provides the no-MMU cache flush implementation for m68k, especially ColdFire-based uClinux systems.

## Important APIs/Data Structures
The important interfaces are `flush_cache_all`, `flush_dcache_range`, `flush_icache_range`, `mcf_cache_push`, `__clear_cache_all`, `__flush_cache_all`, `__flush_icache_all`, `__flush_dcache_all`, `cache_push`, and `cache_clear`. It ends by including `asm-generic/cacheflush.h` for the rest of the generic no-MMU surface.

## Control Flow
Control flow is mostly compile-time via `CACHE_INVALIDATE`, `CACHE_INVALIDATEI`, `CACHE_INVALIDATED`, and `CACHE_PUSH`. Depending on which hardware hooks exist, the inline helpers either execute the appropriate cache op or compile away. `cache_push()` and `cache_clear()` intentionally ignore the supplied address range and perform whole-cache operations where line granularity is unavailable.

## Dependencies
It depends on `linux/mm.h`, `asm/mcfsim.h`, optional low-level cache operation macros, and `mcf_cache_push()` for the write-back path.

## Integration Points
It serves uClinux/no-MMU memory management, DMA, and instruction-cache synchronization needs on simpler m68k systems.

## Risks
Whole-cache operations are conservative and can be expensive. More importantly, code that assumes address-range precision may overestimate what the backend can do, because this implementation often ignores the range and flushes globally.

## Test/Build Signals
Signals are successful no-MMU builds and correct cache coherency on code-loading, DMA, or device I/O paths in uClinux environments.
