# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_arm.cpp

## Purpose
`NativeRegisterContextWindows_arm.cpp` implements native ARM register access for 32-bit Windows ARM hosts.

## Important APIs/data structures
- The file is compiled only for `__arm__` or `_M_ARM`.
- Register sets include ARM general-purpose registers and floating-point/vector registers.
- `GetThreadContextHelper` and `SetThreadContextHelper` wrap `GetThreadContext` and `SetThreadContext` over native `CONTEXT`.
- GPR fields map to `R0`-`R12`, `Sp`, `Lr`, `Pc`, and `Cpsr`.
- FPR fields map to `S`, `D`, `Q`, and `Fpscr` arrays/fields in the Windows ARM `CONTEXT`.

## Control flow
The architecture factory returns `NativeRegisterContextWindows_arm`. Single-register operations validate `RegisterInfo`, classify the LLDB register number as GPR or FPR, fetch a Windows context with the relevant flags, then read or update one field. All-register operations copy the full native `CONTEXT`. Hardware watchpoint APIs currently return unimplemented values.

## Dependencies
The implementation depends on `RegisterInfoPOSIX_arm`, ARM LLDB register enums, `NativeThreadWindows`, Win32 thread-context APIs, `HostInfo`, `RegisterValue`, and Windows register logging.

## Integration points
`NativeThreadWindows` uses this register context on 32-bit ARM Windows. `DoResume(eStateStepping)` relies on generic flags-register writes to set the ARM PState single-step bit, while actual register field access is implemented here.

## Risks
Hardware watchpoints are not implemented for ARM, and `NumSupportedHardwareWatchpoints` returns zero. The factory comment mentions possible WoW64 support as a TODO, so cross-architecture ARM scenarios are not handled. Correctness depends on Windows ARM `CONTEXT` field layout matching LLDB's POSIX-style register info.

## Test/build signals
Build signals require a Windows ARM target configuration. Runtime tests should include GPR/FPR register reads and writes, all-register save/restore, stepping, and clear failure/unsupported behavior for watchpoint APIs.
