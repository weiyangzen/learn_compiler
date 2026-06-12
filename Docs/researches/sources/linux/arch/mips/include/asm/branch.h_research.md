# Research: sources/linux/arch/mips/include/asm/branch.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: mm_isBranchInstr, delay_slot, clear_delay_slot, set_delay_slot, exception_epc, compute_return_epc, MIPS16e_compute_return_epc.
Key structs/enums/typedefs: pt_regs, mm_decoded_insn.
Important macros/constants: _ASM_BRANCH_H, MM_POOL32A_MINOR_MASK, MM_POOL32A_MINOR_SHIFT, MM_MIPS32_COND_FC, BRANCH_LIKELY_TAKEN.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_BRANCH_H, MM_POOL32A_MINOR_MASK, MM_POOL32A_MINOR_SHIFT, MM_MIPS32_COND_FC, BRANCH_LIKELY_TAKEN.

## Dependencies
Direct includes: asm/cpu-features.h, asm/mipsregs.h, asm/ptrace.h, asm/inst.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
