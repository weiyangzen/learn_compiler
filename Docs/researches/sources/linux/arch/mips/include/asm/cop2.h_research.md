# Research: sources/linux/arch/mips/include/asm/cop2.h

## Purpose
For more details.

## Important APIs/Data Structures
Key structs/enums/typedefs: octeon_cop2_state, notifier_block, cu2_ops.
Important macros/constants: __ASM_COP2_H, cop2_save, cop2_restore, cop2_present, cop2_lazy_restore, cu2_notifier.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_COP2_H, cop2_save, cop2_restore, cop2_present, cop2_lazy_restore, cu2_notifier.

## Dependencies
Direct includes: linux/notifier.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
