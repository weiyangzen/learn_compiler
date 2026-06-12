# Research: sources/linux/arch/arc/include/asm/highmem.h

## Purpose
Declares the ARC architecture interface built around `flush_cache_kmaps`, `FIXMAP_SIZE`, and `PKMAP_SIZE`.

## Important APIs/Data Structures
- Inline or declared helpers such as `flush_cache_kmaps`: entry points consumed by ARC low-level code.
- Macros/constants such as `FIXMAP_SIZE`, `PKMAP_SIZE`, `FIXMAP_BASE`, `FIX_KMAP_SLOTS`, `FIX_KMAP_BEGIN`, and `FIX_KMAP_END`: compile-time contract exported by this header.
- Included headers `uapi/asm/page.h`, `asm/kmap_size.h`, and `asm/cacheflush.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_HIGHMEM` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `uapi/asm/page.h`, `asm/kmap_size.h`, and `asm/cacheflush.h`.
- Configuration coupling: `CONFIG_HIGHMEM`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `flush_cache_kmaps`, `FIXMAP_SIZE`, `PKMAP_SIZE`, and `FIXMAP_BASE`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_HIGHMEM`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
