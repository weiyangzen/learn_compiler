# Research: sources/linux/arch/m68k/include/asm/cacheflush_mm.h

## Purpose
This header implements cache and I-cache/D-cache maintenance primitives for MMU-enabled m68k systems, including ColdFire-specific cache line operations and the generic Linux flush hooks used by memory management.

## Important APIs/Data Structures
Important interfaces include `clear_cf_icache`, `clear_cf_dcache`, `clear_cf_bcache`, `flush_cf_icache`, `flush_cf_dcache`, `flush_cf_bcache`, `flush_icache`, `cache_clear`, `cache_push`, `cache_push_v`, `flush_cache_all`, `flush_cache_mm`, `flush_cache_range`, `flush_cache_page`, `flush_dcache_page`, `flush_dcache_folio`, `flush_icache_pages`, `flush_icache_user_page`, `flush_icache_range`, `flush_icache_user_range`, `copy_to_user_page`, and `copy_from_user_page`. The file also defines ColdFire cache control constants and global macros for complete-cache flushes.

## Control Flow
The implementation is heavily configuration-dependent. ColdFire paths define explicit line-by-line clear/flush helpers using cache-line-number loops. Higher-level MM hooks either flush globally, flush address ranges, or push pages back to RAM before invalidating instruction cache so user mappings see fresh code or data.

## Dependencies
It depends on `linux/mm.h`, optionally `asm/mcfsim.h` for ColdFire cache registers, and external implementations of `cache_clear`, `cache_push`, `cache_push_v`, and user-I-cache flush helpers.

## Integration Points
This header is consumed by the MM subsystem, page-copy helpers, exec/fault paths, and DMA or self-modifying-code related code that needs explicit cache coherency.

## Risks
Cache maintenance is architecture-sensitive and easy to over- or under-flush. The header also has to reconcile different cache capabilities across classic m68k and ColdFire, so feature detection and chosen fallbacks are critical.

## Test/Build Signals
Signals include successful MM build, correct instruction coherency after code generation or page faults, and correct DMA/page-cache behavior on MMU-enabled hardware.
