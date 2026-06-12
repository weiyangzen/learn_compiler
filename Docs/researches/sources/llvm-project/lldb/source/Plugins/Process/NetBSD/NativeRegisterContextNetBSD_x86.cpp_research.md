# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeRegisterContextNetBSD_x86.cpp

## Purpose
`NativeRegisterContextNetBSD_x86.cpp` implements NetBSD native register access for i386 and x86_64 targets, including GPR, FPU/xstate, AVX YMM splitting, debug registers, and hardware watchpoint propagation.

## Important APIs/data structures
Important data includes register-number arrays for i386 and x86_64, five `RegisterSet` arrays (GPR, FPU, DBR, AVX, MPX), `m_gpr`, `m_xstate`, `m_dbr`, and `m_regset_offsets`. Key methods include `CreateHostNativeRegisterContextNetBSD`, `ReadRegisterSet`, `WriteRegisterSet`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `CopyHardwareWatchpointsFrom`, `GetOffsetRegSetData`, and `GetYMMSplitReg`.

## Control flow
The factory creates `NativeRegisterContextNetBSD_x86`. Construction chooses an i386 or x86_64 register info interface based on host/target architecture and records byte offsets for FPU/debug sets. Reads map LLDB register numbers to a register set, fetch the native set with ptrace, then copies bytes or reconstructs YMM values from xstate. Writes read the native set, patch bytes, update xstate bits for FPU/SSE/YMM writes, and write the set back.

## Dependencies
The file is compiled only for `__i386__` or `__x86_64__`. It depends on NetBSD `reg`, `dbreg`, `xstate`, ptrace/xstate headers, LLDB x86 register info classes, x86 debug-register helper utilities, host architecture info, and utility functions for tag-word and YMM conversion.

## Integration points
`NativeThreadNetBSD` creates this context through the base factory. `NativeProcessNetBSD` uses thread register contexts for watchpoint hit detection, breakpoint/watchpoint setup, and copying watchpoints to new LWPs.

## Risks
MPX register sets are listed but not actually supported for direct access. AVX support depends on kernel-reported xstate feature bits. Incorrect offset calculations would corrupt register values. Host/target architecture assumptions are explicit and abort on unhandled machines.

## Test/build signals
Build signals include NetBSD x86 system header compatibility. Functional signals include GPR read/write, x87 tag conversion, XMM/YMM read/write, debug-register watchpoint setup, clone watchpoint copying, and 32-bit target behavior on 64-bit hosts.
