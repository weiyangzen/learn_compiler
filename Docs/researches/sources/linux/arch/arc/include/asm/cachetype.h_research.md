# Research: sources/linux/arch/arc/include/asm/cachetype.h

## Purpose
Defines the cache-aliasing capability predicates for ARC in this kernel configuration model.

## Important APIs/Data Structures
- Macros/constants such as `cpu_dcache_is_aliasing` and `cpu_icache_is_aliasing`: compile-time contract exported by this header.

## Control Flow
The entire behavior is encoded as macros: `cpu_dcache_is_aliasing()` is hardwired to `false` while `cpu_icache_is_aliasing()` is hardwired to `true`, so consumers compile down to constant branches or dead code elimination rather than runtime checks.

## Dependencies
- This file is mostly self-contained within the architecture subtree and depends mainly on the standard Alpha/ARC low-level environment.

## Integration Points
Used by cache-flush and MM code that needs to know whether data or instruction cache aliasing rules require extra maintenance.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
