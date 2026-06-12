# Research: sources/linux/arch/mips/include/asm/bcache.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: bc_enable, bc_disable, bc_wback_inv, bc_inv, bc_prefetch_enable, bc_prefetch_disable, bc_prefetch_is_enabled.
Key structs/enums/typedefs: bcache_ops.
Important macros/constants: _ASM_BCACHE_H, bc_enable, bc_disable, bc_wback_inv, bc_inv, bc_prefetch_enable, bc_prefetch_disable, bc_prefetch_is_enabled.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_BCACHE_H, bc_enable, bc_disable, bc_wback_inv, bc_inv, bc_prefetch_enable, bc_prefetch_disable, bc_prefetch_is_enabled.

## Dependencies
Direct includes: linux/types.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
