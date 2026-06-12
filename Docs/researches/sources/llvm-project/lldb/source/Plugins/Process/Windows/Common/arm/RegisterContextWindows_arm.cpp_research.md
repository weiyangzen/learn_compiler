# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/arm/RegisterContextWindows_arm.cpp

## Purpose
Implements the ARM Windows register context. It maps LLDB ARM register metadata to fields in the Windows ARM `CONTEXT` and supports reading/writing GPR, scalar floating-point, double, quad, and FPSCR registers.

## Important APIs and Data Structures
The file defines `g_register_infos_arm`, `g_gpr_reg_indices`, `g_fpu_reg_indices`, and two `RegisterSet` entries. Methods implement register count, register info lookup, register set access, `ReadRegister`, and `WriteRegister`.

## Control flow
Reads first refresh the base `CONTEXT`, then switch on the LLDB register number and copy from `m_context` fields such as `R0`-`R12`, `Sp`, `Lr`, `Pc`, `Cpsr`, `S`, `D`, `Q`, and `Fpscr`. Writes refresh the full context, update one field or vector lane, and call `ApplyAllRegisterValues`.

## Dependencies
This file is compiled only for `__arm__` or `_M_ARM`. It depends on Windows host-thread/context APIs, LLDB ARM register info definitions from `RegisterInfos_arm.h`, and the shared `RegisterContextWindows` base.

## Integration points
`TargetThreadWindows` creates this context for ARM Windows targets. Process stop handling uses it for PC/flags operations and watchpoint code inherits base behavior, though hardware breakpoints are not implemented for this architecture in the base.

## Risks
Register-info offsets are defined as zero macros, so correctness relies entirely on explicit switch logic. Quad/vector register byte copies must match Windows `CONTEXT` layout. Hardware breakpoints are unsupported on ARM in the shared base.

## Test/Build Signals
ARM Windows builds should compile this file under the architecture gate. Tests should read/write representative GPR, PC, CPSR, S/D/Q registers, and verify unsupported hardware watchpoint behavior.
