# Research: sources/linux/arch/mips/include/asm/cacheops.h

## Purpose
Cache operations for the cache instruction.

## Important APIs/Data Structures
Important macros/constants: __ASM_CACHEOPS_H, CacheOp_Cache, CacheOp_Op, Cache_I, Cache_D, Cache_T, Cache_V, Cache_S, Index_Writeback_Inv, Index_Load_Tag, Index_Store_Tag, Hit_Invalidate.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_CACHEOPS_H, CacheOp_Cache, CacheOp_Op, Cache_I, Cache_D, Cache_T, Cache_V, Cache_S.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
