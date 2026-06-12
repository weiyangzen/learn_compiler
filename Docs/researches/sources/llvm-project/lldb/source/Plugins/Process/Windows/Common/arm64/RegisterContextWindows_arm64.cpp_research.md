# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/arm64/RegisterContextWindows_arm64.cpp

## Purpose
Implements the ARM64 Windows register context. It exposes x/w general-purpose registers, PC/SP/LR/FP/CPSR, SIMD vector registers, scalar float/double views, FPSR, and FPCR through LLDB register APIs.

## Important APIs and Data Structures
Important data includes `g_register_infos_arm64_le`, `g_gpr_reg_indices`, `g_fpu_reg_indices`, and `g_register_sets`. Methods implement register metadata access plus `ReadRegister` and `WriteRegister` over Windows ARM64 `CONTEXT`.

## Control flow
Reads refresh the shared context and switch on the LLDB register number. X registers are read from `m_context.X`, W registers are low 32-bit views of X registers, special GPRs come from `Fp`, `Sp`, `Lr`, `Pc`, and `Cpsr`, and vector/scalar FP values come from `m_context.V`, `Fpsr`, and `Fpcr`. Writes refresh, update one native field, and apply the whole context.

## Dependencies
This file is compiled only for `__aarch64__` or `_M_ARM64`. It depends on Windows context fields, `RegisterInfos_arm64.h`, `RegisterValue`, and `RegisterContextWindows`.

## Integration points
`TargetThreadWindows` creates this context for ARM64 Windows targets. Process breakpoint handling uses the PC and CPSR-related generic mappings, and single-step uses the generic flags register path.

## Risks
The write switch handles full X registers and vector registers but does not include W-register aliases, so writing W aliases may fail. Vector register layout must match Windows `CONTEXT::V`. Hardware watchpoints are unsupported by the shared base for ARM64.

## Test/Build Signals
ARM64 Windows builds should compile the gated file. Tests should cover X/W reads, special GPR reads/writes, vector/scalar FP reads/writes, PC adjustment at breakpoints, and single-step behavior.
