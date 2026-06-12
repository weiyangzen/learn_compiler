# Research: sources/linux/arch/nios2/include/asm/cacheflush.h

## Purpose
Defines the architecture contract for `sources/linux/arch/nios2/include/asm/cacheflush.h` through macros, inline helpers, declarations, or data-structure layouts that other code must match exactly.

## Important APIs/Data Structures
- macro `_ASM_NIOS2_CACHEFLUSH_H`
- macro `PG_dcache_clean`
- macro `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`
- macro `flush_dcache_folio`
- macro `flush_icache_pages`
- macro `flush_cache_vmap`
- macro `flush_cache_vmap_early`
- macro `flush_cache_vunmap`
- extern `void flush_cache_all(void)`
- extern `void flush_cache_mm(struct mm_struct *mm)`

## Control Flow
- This header contributes compile-time control flow by defining constants, declarations, or assembler interfaces that other translation units expand or include.

## Dependencies
- Included headers: `linux/mm_types.h`.
- Externally supplied symbols referenced directly here include `void flush_cache_all(void)`, `void flush_cache_mm(struct mm_struct *mm)`, `void flush_cache_dup_mm(struct mm_struct *mm)`, `void flush_cache_range(struct vm_area_struct *vma, unsigned long start, unsigned long end)`, `void flush_cache_page(struct vm_area_struct *vma, unsigned long vmaddr, unsigned long pfn)`, `void flush_icache_range(unsigned long start, unsigned long end)`.

## Integration Points
- Included by other translation units, so any macro, inline helper, or structure layout change propagates into every consumer at compile time.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Header changes can create broad ABI or code-generation fallout because consumers inline the resulting definitions rather than calling through a stable boundary.

## Test/Build Signals
- The header contributes no standalone tests; build success and downstream runtime behavior are the practical validation signals.
