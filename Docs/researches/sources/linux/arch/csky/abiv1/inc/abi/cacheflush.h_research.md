# Research: sources/linux/arch/csky/abiv1/inc/abi/cacheflush.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ABI_CSKY_CACHEFLUSH_H, ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE, flush_dcache_folio, flush_cache_mm, flush_cache_page, flush_cache_dup_mm. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: flush_kernel_vmap_range, invalidate_kernel_vmap_range, flush_anon_page. Structures or typed state: page, folio, vm_area_struct. Notable macros/constants: __ABI_CSKY_CACHEFLUSH_H, ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE, flush_dcache_folio, flush_cache_mm, flush_cache_page, flush_cache_dup_mm, flush_dcache_mmap_lock, flush_dcache_mmap_unlock. External interfaces referenced or declared: flush_dcache_page, flush_cache_range. Direct header dependencies start with: linux/mm.h, asm/string.h, asm/cache.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes linux/mm.h, asm/string.h, asm/cache.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. It also relies on externally provided symbols such as flush_dcache_page, flush_cache_range. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
