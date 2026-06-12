# Research: sources/linux/arch/arm/include/asm/cache.h

## Purpose
Defines basic ARM cacheline alignment constants and cache-related allocation constraints for DMA and slab objects.

## Important APIs/data structures
- `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`
- `ARCH_DMA_MINALIGN`
- Optional `ARCH_SLAB_MINALIGN` for EABI on ARMv5+
- `__read_mostly` section attribute
- Optional `cache_line_size()` prototype

## Control flow
No runtime control flow; the header is declarative. Conditional compilation only enables the slab alignment rule and optional `cache_line_size()` prototype.

## Dependencies
Depends on `CONFIG_ARM_L1_CACHE_SHIFT`, `CONFIG_AEABI`, architecture version macros, and optionally `CONFIG_ARCH_HAS_CACHE_LINE_SIZE`.

## Integration points
Used by generic allocation code, DMA mapping assumptions, and data placement annotations across the ARM kernel.

## Risks
Wrong cacheline sizing or DMA alignment values can create subtle coherency bugs. The file’s comments make clear that `kmalloc()` output may be used for DMA, so these constants carry real hardware implications.

## Test/build signals
Build signal is propagation of the constants into generic headers and allocators. Runtime validation is indirect via correct DMA/cache behavior.
