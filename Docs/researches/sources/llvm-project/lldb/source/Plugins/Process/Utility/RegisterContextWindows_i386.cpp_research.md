# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextWindows_i386.cpp

## Purpose
Provides Windows i386 register metadata through a compact static GPR-only table.

## Important APIs/data structures
Defines a local `GPR` struct, `GPR_OFFSET` and `DEFINE_GPR` macros, static `g_register_infos_i386`, and implements register info, total count, user count, and GPR size.

## Control flow
Construction asserts that the target machine is `llvm::Triple::x86`. Metadata methods return the static table and its size. The table maps EHFrame, DWARF, generic, process-plugin, and LLDB register numbers for the i386 general-purpose register set.

## Dependencies
Depends on the paired header, `RegisterContext_x86.h`, x86 register enums, and LLDB defines.

## Integration points
Used by Windows i386 process support to describe the register layout expected by LLDB clients.

## Risks
Only GPRs are represented here; no FPU, SIMD, or debug registers are included. The constructor assertion makes this provider unsuitable for x86_64 or compatibility use without additional code.

## Test/build signals
Build signals include successful static table construction. Runtime signals include correct Windows i386 register names, generic PC/SP/FP/flags mapping, and user register count.
