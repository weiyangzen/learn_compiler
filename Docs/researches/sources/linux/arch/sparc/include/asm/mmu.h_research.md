# Research: sources/linux/arch/sparc/include/asm/mmu.h

## Purpose
Architecture wrapper that selects SPARC32 or SPARC64 MMU context/type definitions.

## Important APIs/Data Structures
- Includes `mmu_64.h` or `mmu_32.h`.
- No new local APIs.

## Control Flow
Compile-time dispatch picks the relevant MMU definitions for the target build.

## Dependencies
- Depends on architecture width.

## Integration Points
Generic SPARC MM code includes this wrapper to receive the correct `mm_context_t` and associated helpers.

## Risks
Only selection risk exists here.

## Test/Build Signals
Build signal is successful inclusion in both SPARC32 and SPARC64 memory-management code.
