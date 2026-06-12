# Research: sources/linux/arch/arc/include/asm/cache.h

## Purpose
Declares the ARC architecture interface built around `L1_CACHE_SHIFT` and `L1_CACHE_BYTES`.

## Important APIs/Data Structures
- Macros/constants such as `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, `CACHE_LINE_MASK`, `ARC_UNCACHED_ADDR_SPACE`, `arc_read_uncached_32`, and `arc_write_uncached_32`: compile-time contract exported by this header.
- Included headers `linux/build_bug.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_CACHE_LINE_SHIFT`, `CONFIG_ARC_HAS_LL64`, and `CONFIG_ARC_HAS_LLSC` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/build_bug.h`.
- Configuration coupling: `CONFIG_ARC_CACHE_LINE_SHIFT`, `CONFIG_ARC_HAS_LL64`, and `CONFIG_ARC_HAS_LLSC`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, and `CACHE_LINE_MASK`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_CACHE_LINE_SHIFT`, `CONFIG_ARC_HAS_LL64`, and `CONFIG_ARC_HAS_LLSC`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
