# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/x64/RegisterContextWindows_x64.cpp

## Purpose
Implements the x86-64 Windows register context. It defines LLDB register metadata for 64-bit GPRs, subregister aliases, flags, and XMM registers, then maps reads and writes to Windows x64 `CONTEXT` fields.

## Important APIs and Data Structures
The file defines `RegisterIndex`, `g_register_infos`, GPR/FPU register-index arrays, and two register sets. Methods implement metadata access plus `ReadRegister` and `WriteRegister`. Register metadata includes DWARF, generic, and LLDB register numbers from the x86 utility enums.

## Control flow
Reads refresh the full context, switch on LLDB register number, and return either native 64-bit fields, low 32/16/8-bit aliases, high-byte aliases, flags, or XMM bytes. Writes refresh the full context, update full 64-bit GPRs, flags, or XMM fields, then call `ApplyAllRegisterValues`.

## Dependencies
This file is compiled for `__x86_64__` or `_M_X64`. It depends on Windows `CONTEXT`, LLDB x86 register enums, `RegisterContext_x86`, `RegisterValue`, and the shared Windows register context.

## Integration points
`TargetThreadWindows` creates this context for x64 Windows targets. `RegisterContextWindows` base hardware watchpoints operate on the same debug-register fields in `CONTEXT`. Breakpoint handling and single-step depend on PC and flags generic register mappings.

## Risks
Writes only handle full-width GPRs, flags, and XMM registers; writes to subregister aliases are not implemented. Correctness depends on the register metadata order matching register set indices. XMM byte copies must match Windows context layout. The file is gated on `_M_X64`, while some other code checks `_M_AMD64`; inconsistent macro use can matter for toolchains.

## Test/Build Signals
x64 Windows tests should cover reading all aliases, writing full registers and XMM values, generic PC/SP/FP/flags lookup, single-step trap flag, and hardware watchpoint add/remove/trigger paths.
