# Research: sources/linux/arch/sh/include/asm/cacheflush.h

## Purpose
Defines the SH cache flush interface, the local flusher callback table, and the helper wrappers generic MM code uses for cache and icache maintenance.

## Important APIs/Data Structures
- Primary callable routines include `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_dcache_folio`, `flush_icache_range`, `flush_cache_sigtramp`, `__flush_anon_page`, `kmap_coherent_init`, ....
- Key data structures or typed layouts include `struct flusher_data`.
- Important macros and constants include `__ASM_SH_CACHEFLUSH_H`, `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_dcache_folio`, `flush_icache_user_range`, `flush_icache_pages`, `ARCH_HAS_FLUSH_ANON_PAGE`, `ARCH_IMPLEMENTS_FLUSH_KERNEL_VMAP_RANGE`, `flush_cache_vmap(start, end)`, ....
- Direct include dependencies visible in the file are `<linux/mm.h>`.

## Control Flow
- The file's executable flow is concentrated in `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_dcache_folio`, `flush_icache_range`, `flush_cache_sigtramp`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/mm.h>`.
- Cross-file linkage is visible through extern declarations like `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_cache_page`, `flush_cache_range`, `flush_icache_range`, `flush_cache_sigtramp`, `__flush_anon_page`, ....

## Integration Points
- Used by SH memory-management and exec paths whenever mappings change or generated code must become instruction-visible.
- The exported flusher callbacks let CPU-family cache init code install the correct maintenance implementation at runtime.

## Risks
- Cache maintenance mistakes can leave stale instructions or dirty data visible to other mappings, which usually shows up as sporadic faults or silent corruption.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_dcache_folio`, `flush_icache_range`, `flush_cache_sigtramp`, ....
- File shape signal: this header is 126 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
