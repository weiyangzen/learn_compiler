# Research: sources/linux/arch/powerpc/include/asm/cacheflush.h

## Purpose
Defines PowerPC cache and icache flush interfaces used by MM, text modification, and page state tracking. It provides both page-level state bookkeeping and address-range maintenance helpers.

## Important APIs/Data Structures
Important APIs are `PG_dcache_clean`, `flush_cache_vmap()` on Book3S 64, `flush_dcache_folio/page()`, `flush_icache_range()`, `flush_icache_user_page()`, `flush_dcache_icache_folio()`, `flush_dcache_range()`, `clean_dcache_range()`, `invalidate_dcache_range()`, and `flush_instruction_cache()`.

## Control Flow
Range helpers compute cache-line boundaries from `l1_dcache_shift()/bytes()`, iterate each line with `dcbf`, `dcbst`, or `dcbi`, and bracket operations with `mb()` as required. Page-level helpers lazily clear the `PG_dcache_clean` flag so later user mapping or icache sync paths know work is needed; Book3S 64 additionally issues `ptesync` in `flush_cache_vmap()` to avoid spurious faults after new kernel mappings.

## Dependencies
Depends on MM types, CPU feature detection, cache geometry/instruction helpers from `cache.h`, and generic cacheflush fallbacks. Some behavior is architecture-family-specific such as coherent icache short-circuiting or 44x `flush_instruction_cache()`.

## Integration Points
Integrated into executable mapping changes, user-page preparation, vmalloc/ioremap setup, and DMA/cache coherency paths across PowerPC.

## Risks
Incorrect line coverage or missing barriers can leave stale data or instructions visible to the CPU. The lazily tracked `PG_dcache_clean` state is also subtle because its correctness depends on all modifying paths honoring the contract.

## Test/Build Signals
Build signals are successful compilation across PPC families with varying cache capabilities. Runtime signals include reliable code patching/module execution, correct user text faults, and coherent data visibility after cache-sensitive operations.
