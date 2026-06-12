# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeRegisterContextNetBSD_x86.h

## Purpose
`NativeRegisterContextNetBSD_x86.h` declares the x86/i386 NetBSD native register context.

## Important APIs/data structures
`NativeRegisterContextNetBSD_x86` derives from `NativeRegisterContextNetBSD` and `NativeRegisterContextDBReg_x86`. It overrides register-set enumeration, single-register read/write, all-GPR read/write, and hardware watchpoint copying. Private `RegSetKind` identifies GP, FP, DB, YMM, and MPX sets, with storage arrays for `struct reg`, `struct xstate`, and `struct dbreg`.

## Control flow
Public register operations map through private helpers that determine the native register set, fetch or store that set, and calculate set-relative offsets. YMM handling uses split pointers into xstate XMM and high-128 regions.

## Dependencies
The header is guarded for i386/x86_64 builds and depends on NetBSD machine register headers, x86 register enums, `RegisterContext_x86`, `NativeRegisterContextDBReg_x86`, and the NetBSD common register context.

## Integration points
This class is the concrete register context created by `NativeRegisterContextNetBSD::CreateHostNativeRegisterContextNetBSD` on x86 NetBSD. Thread hardware breakpoint/watchpoint methods delegate to its DBReg base behavior.

## Risks
The declaration exposes MPX as a set kind even though implementation rejects MPX direct access. Array sizes depend on system struct definitions matching ptrace ABI expectations.

## Test/build signals
Build signals include availability of NetBSD x86 headers and virtual override compatibility. Runtime signals include register set enumeration and hardware breakpoint/watchpoint operations.
