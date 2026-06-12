# Research: sources/linux/arch/sparc/include/asm/mmu_context.h

## Purpose
Wrapper selecting the SPARC32 or SPARC64 MMU context-switch implementation.

## Important APIs/Data Structures
- Includes `mmu_context_64.h` or `mmu_context_32.h`.
- No local APIs of its own.

## Control Flow
Preprocessor selection routes generic context-management code to the correct architecture-specific implementation.

## Dependencies
- Depends on target architecture width.

## Integration Points
Core Linux MM code includes this wrapper for `switch_mm`, `init_new_context`, and related hooks.

## Risks
Only selection correctness matters locally.

## Test/Build Signals
Build signal is successful MM context hook compilation on both variants.
