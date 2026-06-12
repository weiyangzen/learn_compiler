# Research: sources/linux/include/asm-generic/agp.h

## Purpose
Provides default AGP cache/page mapping hooks for architectures without special AGP handling.

## Important APIs/Data Structures
Defines `map_page_into_agp(page)` and `unmap_page_from_agp(page)` as no-ops, and `flush_agp_cache()` as `mb()`.

## Control Flow
There is no runtime branching. The macros expand inline at call sites.

## Dependencies
Includes `asm/io.h` for memory-barrier and I/O context; `flush_agp_cache()` depends on `mb()`.

## Integration Points
Used by AGP/GART code as a generic fallback when no architecture-specific cache maintenance is required.

## Risks
Architectures that need real cache maintenance must override this header. Using no-op mapping hooks on a non-coherent architecture would risk stale or incoherent AGP memory.

## Test/Build Signals
Build signal is successful AGP compilation on architectures using asm-generic fallback. Runtime signal is correct graphics/AGP operation without cache-coherency failures.
