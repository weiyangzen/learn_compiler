# Research: sources/linux/arch/csky/include/asm/highmem.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_HIGHMEM_H, HIGHMEM_DEBUG, LAST_PKMAP, LAST_PKMAP_MASK, PKMAP_NR, PKMAP_ADDR. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Notable macros/constants: __ASM_CSKY_HIGHMEM_H, HIGHMEM_DEBUG, LAST_PKMAP, LAST_PKMAP_MASK, PKMAP_NR, PKMAP_ADDR, ARCH_HAS_KMAP_FLUSH_TLB, flush_cache_kmaps. External interfaces referenced or declared: highend_pfn, pkmap_page_table, kmap_flush_tlb, kmap_init. Direct header dependencies start with: linux/init.h, linux/interrupt.h, linux/uaccess.h, asm/kmap_size.h, asm/cache.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes linux/init.h, linux/interrupt.h, linux/uaccess.h, asm/kmap_size.h, asm/cache.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. It also relies on externally provided symbols such as highend_pfn, pkmap_page_table, kmap_flush_tlb, kmap_init. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
