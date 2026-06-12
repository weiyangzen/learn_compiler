# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/x86/RegisterContextWindows_x86.cpp

## Purpose
Implements the 32-bit x86 Windows register context. It exposes basic GPR/control registers and flags through LLDB register metadata and maps them to Windows i386 `CONTEXT` fields.

## Important APIs and Data Structures
The file defines `RegisterIndex`, `g_register_infos`, `g_gpr_reg_indices`, and one GPR register set. It implements metadata access, `ReadRegister`, `WriteRegister`, and `ReadRegisterHelper`.

## Control flow
Reads refresh the cached context, switch on LLDB i386 register numbers, validate required `CONTEXT` flags through `ReadRegisterHelper`, and return 32-bit values. Writes refresh the context, update the target field, log the write, and apply the entire context.

## Dependencies
This file is compiled only for `__i386__` or `_M_IX86`. It depends on Windows context APIs, `ProcessWindowsLog`, LLDB x86 register enums, `RegisterContext_x86`, and the shared Windows register context.

## Integration points
`TargetThreadWindows` creates this class for 32-bit Windows targets on matching hosts. The base class provides x86 debug-register watchpoint support. Generic PC/SP/FP/flags mappings are used by breakpoint and stepping logic.

## Risks
Only core GPR/control registers are exposed; no FPU/SIMD register set is declared here. Write operations do not reject unknown registers after logging, so an unknown write can still call `ApplyAllRegisterValues` without a targeted update. Cross-architecture debugging is unavailable when this file is compiled out.

## Test/Build Signals
i386 Windows tests should cover reading and writing each declared register, generic register lookup, single-step trap flag, and hardware watchpoint behavior. Build tests should compile the `_M_IX86` path.
