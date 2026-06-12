# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeRegisterContextFreeBSD_x86.h

## Purpose
Declares the FreeBSD x86 native register-context class used by lldb-server when debugging i386 or x86_64 threads on FreeBSD.

## Important APIs/data structures
`NativeRegisterContextFreeBSD_x86` derives from `NativeRegisterContextFreeBSD` and `NativeRegisterContextDBReg_x86`. Its public API overrides register-set enumeration, single-register read/write, full GPR buffer read/write, and hardware watchpoint copying. Internally it stores `m_gpr`, `m_fpr`, `m_dbr`, `m_xsave`, XSAVE offsets, and register-set byte-offset bases.

## Control flow
The header shapes the implementation around `RegSetKind`, so register operations first classify a register and then use a matching ptrace-backed buffer. `GetOffsetRegSetData` translates LLDB register offsets into per-set buffer offsets. `GetYMMSplitReg` exposes the split XMM plus YMM-high layout used to read and write 256-bit YMM registers through XSAVE.

## Dependencies
The declarations depend on FreeBSD system register structs from `<machine/reg.h>` and ptrace declarations, plus LLDB utility register definitions for x86. The debug-register behavior is inherited from `NativeRegisterContextDBReg_x86`.

## Integration points
Instances are created by the FreeBSD register-context factory and are owned by `NativeThreadFreeBSD`. The class is the bridge between FreeBSD ptrace register blobs and LLDB's `RegisterInfo`/`RegisterValue` abstractions.

## Risks
The class is compiled only for x86-family hosts, so non-x86 FreeBSD paths must use other specializations. `LLDB_INVALID_XSAVE_OFFSET` is used as a sentinel for unavailable extended state, and callers must handle unsupported YMM/MPX paths cleanly.

## Test/build signals
Header compilation validates availability of FreeBSD machine register types and x86 LLDB register enums. Useful test signals are successful creation on i386/x86_64, correct register-set counts, and inherited watchpoint operations using the same debug-register storage as the implementation file.
