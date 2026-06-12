# Research: sources/linux/arch/parisc/include/asm/cacheflush.h

## Purpose
Architecture header that defines PARISC data/instruction cache flush interfaces used by MM and executable mappings.

## Important APIs/Data Structures
Defined inline/local routines: `flush_dcache_page`. Important macros/constants: `flush_cache_dup_mm`, `flush_kernel_dcache_range`, `ARCH_IMPLEMENTS_FLUSH_KERNEL_VMAP_RANGE`, `flush_cache_vmap_early`, `flush_dcache_folio`, `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_dcache_mmap_lock`, `flush_dcache_mmap_unlock`, `flush_dcache_mmap_lock_irqsave`, `flush_dcache_mmap_unlock_irqrestore`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `linux/mm.h`, `linux/uaccess.h`, `asm/tlbflush.h`, `linux/jump_label.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
