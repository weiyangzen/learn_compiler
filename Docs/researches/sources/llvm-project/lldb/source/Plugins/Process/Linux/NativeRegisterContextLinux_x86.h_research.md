# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_x86.h

## Purpose
This header declares the x86 Linux native register-context class for i386 and x86_64. It combines generic Linux register access with x86 hardware debug-register support.

## Important APIs/data structures
`NativeRegisterContextLinux_x86` derives from `NativeRegisterContextLinux` and `NativeRegisterContextDBReg_x86`. It declares register-set enumeration, individual/all-register access, syscall and mmap metadata providers, debug-register lookup, FPR read/write, ptrace offset calculation, and XSTATE/AVX/MPX helpers. Private state includes `XStateType`, `RegSet`, `RegInfo`, allocated `FPR` XSTATE storage, `YMM`, `MPX`, GPR storage, and FPR offset metadata.

## Control flow
The public API exposes the LLDB register-context surface, while private helpers determine feature availability and translate between logical LLDB registers and Linux XSAVE/FXSAVE buffers. `GetFPRBuffer` and `GetFPRSize` depend on the runtime `XStateType`.

## Dependencies
It depends on `NativeRegisterContextLinux`, `NativeRegisterContextDBReg_x86`, `RegisterContextLinux_x86`, `RegisterContext_x86`, x86 register enums, `<optional>`, and `<sys/uio.h>`.

## Integration points
The implementation uses this declaration for x86 Linux native debugging. Process-level syscall helpers query `GetSyscallData` and `GetMmapData`; hardware debug support queries `GetDR`.

## Risks
The header exposes a large amount of feature-dependent private state. Any new x86 register set must be added to `RegSet`, `RegInfo`, register-set arrays, feature detection, and XSTATE copy logic together. `GetGPRBuffer` always returns the x86_64-sized storage, so register-info size methods determine how much is actually used.

## Test/build signals
Compilation on both i386 and x86_64 is important. Runtime test signals include register-set availability counts under different CPU feature sets and debug-register lookup for DR0-DR7.
