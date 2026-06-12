# Research: sources/linux/arch/arm/mach-rpc/include/mach/memory.h

## Purpose
Defines Acorn/RPC memory-layout constants needed by cache-flush and sparsemem logic.

## Important APIs/Data Structures
- `FLUSH_BASE_PHYS` and `FLUSH_BASE` identify the cache-flush ROM/virtual region.
- `MAX_PHYSMEM_BITS` and `SECTION_SIZE_BITS` describe the sparsemem geometry assumptions for this machine family.

## Control Flow
No runtime logic. The constants are consumed by low-level MM and hardware-map code.

## Dependencies
Standalone architecture header for RPC-specific memory assumptions.

## Integration Points
Included by `hardware.h` and therefore indirectly affects most RPC machine files.

## Risks
Incorrect sparsemem or flush-region definitions would destabilize low-level MM behavior on a legacy platform that already depends on custom mappings.

## Test/Build Signals
Validation is indirect through successful memory initialization and cache-flush behavior on RPC systems.
