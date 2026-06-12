# Research: sources/linux/arch/mips/include/asm/cacheflush.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: flush_dcache_folio, flush_dcache_page, flush_anon_page, flush_cache_vmap, flush_cache_vunmap, kunmap_noncoherent, flush_kernel_vmap_range, invalidate_kernel_vmap_range.
Key structs/enums/typedefs: mm_struct, vm_area_struct, folio, page.
Important macros/constants: _ASM_CACHEFLUSH_H, PG_dcache_dirty, folio_test_dcache_dirty, folio_set_dcache_dirty, folio_clear_dcache_dirty, flush_cache_dup_mm, ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE, flush_dcache_folio, flush_dcache_mmap_lock, flush_dcache_mmap_unlock, ARCH_HAS_FLUSH_ANON_PAGE, flush_cache_vmap_early.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_CACHEFLUSH_H, PG_dcache_dirty, folio_test_dcache_dirty, folio_set_dcache_dirty, folio_clear_dcache_dirty, flush_cache_dup_mm, ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE, flush_dcache_folio.

## Dependencies
Direct includes: linux/mm.h, asm/cpu-features.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
