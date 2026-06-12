# Research: sources/linux/arch/arc/include/asm/cacheflush.h

## Purpose
Declares the ARC architecture interface built around `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE` and `flush_dcache_folio`.

## Important APIs/Data Structures
- Macros/constants such as `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_dcache_folio`, `flush_dcache_mmap_lock`, `flush_dcache_mmap_unlock`, `flush_cache_vmap`, and `flush_cache_vmap_early`: compile-time contract exported by this header.
- Included headers `linux/mm.h` and `asm/shmparam.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/mm.h` and `asm/shmparam.h`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_dcache_folio`, and `flush_dcache_mmap_lock`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `linux/mm.h` and `asm/shmparam.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
