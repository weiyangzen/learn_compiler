# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_i386.h

## Purpose
This header emits i386 `RegisterInfo` metadata when included with `DECLARE_REGISTER_INFOS_I386_STRUCT`. It covers 32-bit GPRs, pseudo GPR aliases, i387/FXSAVE floating-point state, XMM/YMM, MPX, and debug registers.

## Important APIs/data structures
The header computes offsets into `GPR`, `UserArea`, `FPR_i386`, `FPR`, `FXSAVE`, and `XSAVE` using macros defined or expected in the including context. It defines macros for GPRs, FPR control fields, ST/MM/XMM/YMM registers, MPX BNDR/BNDC registers, debug registers, and 16-bit/8-bit GPR pseudo registers. `g_register_infos_i386` is the emitted table, checked against `k_num_registers_i386`.

## Control flow
The file is declarative and macro-expanded under `DECLARE_REGISTER_INFOS_I386_STRUCT`. It undefines its helper macros after emitting the table to reduce leakage.

## Dependencies
It includes LLVM compiler helpers and C integer/size headers. It depends on x86 layout types from `RegisterContext_x86.h`, i386 LLDB register enum names, and `RegisterContextPOSIX_x86` containment/invalidation arrays supplied by the including environment.

## Integration points
POSIX x86 register contexts include this table to expose i386 register metadata. It connects architectural aliases like ax/al/ah and MM/ST overlap to LLDB invalidation logic.

## Risks
Many offsets depend on nested save-area layouts and are platform-sensitive. The YMM offset is assembled from XMM and high-half assumptions. The static assertion message names x86_64 even though it checks i386, which could confuse failures.

## Test/build signals
Build catches missing macros and register enum names. Runtime tests should verify pseudo-register invalidation, ST/MM overlap, YMM assembly offsets, MPX register sizes, and total count against `k_num_registers_i386`.
