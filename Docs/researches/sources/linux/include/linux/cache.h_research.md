# Research: sources/linux/include/linux/cache.h

## Purpose
Defines cacheline alignment, read-mostly placement, read-only-after-init placement, cacheline group markers, and DMA minimum alignment defaults.

## Important APIs/Data Structures
Macros include `L1_CACHE_ALIGN`, `SMP_CACHE_ALIGN`, `LARGEST_ALIGN`, `__read_mostly`, `__ro_after_init`, cacheline alignment attributes, cacheline group begin/end markers, group assertions, `CACHELINE_PADDING`, `cache_line_size()`, and `ARCH_DMA_MINALIGN`.

## Control Flow
There is no runtime control flow except `cache_line_size()` when not supplied by the architecture. Macros affect object layout and linker sections at compile time.

## Dependencies
Includes UAPI kernel alignment helpers, VDSO cache definitions, and architecture cache definitions.

## Integration Points
Used throughout core kernel and drivers to reduce false sharing, express hot/cold data placement, and satisfy DMA alignment constraints.

## Risks
Overuse of cacheline alignment increases memory footprint. Incorrect group assertions or section attributes can break structure layout or linker expectations.

## Test/Build Signals
Build-time layout assertions are primary. Performance-sensitive changes need cacheline layout inspection and architecture matrix builds.
