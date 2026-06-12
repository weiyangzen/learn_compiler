# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_x86_64.cpp

## Purpose
`NativeRegisterContextWindows_x86_64.cpp` implements native x86_64 register access for Windows and dispatches 32-bit targets to the WoW64 context.

## Important APIs/data structures
- The file is compiled only for x86_64 builds.
- The factory returns `NativeRegisterContextWindows_WoW64` for 4-byte target address size and `NativeRegisterContextWindows_x86_64` otherwise.
- Register sets include x86_64 GPRs and XMM FPRs.
- GPR helpers map LLDB register numbers to `Rax`-`R15`, `Rip`, `EFlags`, and segment fields in `CONTEXT`.
- FPR helpers copy `Xmm0`-`Xmm15`.
- DR helpers manage `Dr0`-`Dr7` for hardware watchpoints.

## Control flow
Register reads/writes validate register metadata, classify as GPR, FPR, or DR, fetch the relevant `CONTEXT`, and read or update a field. All-register operations copy native `CONTEXT`. Watchpoint setup validates size and access flags, finds a vacant DR slot, clears it, writes DR7 control bits, and sets the matching DR address register.

## Dependencies
The implementation depends on x86_64 and i386 Windows register-info providers, the WoW64 register context, `NativeThreadWindows`, Win32 context APIs, `HostInfo`, `RegisterValue`, and Windows register logging.

## Integration points
`NativeThreadWindows` uses this factory for both native x64 and WoW64 inferiors on 64-bit hosts. `NativeProcessWindows` uses its register and watchpoint operations for stepping, breakpoint PC correction, and watchpoint stop reporting.

## Risks
The factory assumes address size is sufficient to distinguish WoW64 from native x64. XMM coverage is present, but broader AVX state is not exposed here. DR4/DR5 are obsolete and rejected. Debug-register programming supports at most four hardware watchpoints and requires correct DR7 bit encoding.

## Test/build signals
Tests should cover native x64 GPR/FPR/DR reads and writes, all-register save/restore, single-step through RFlags, software breakpoint PC adjustment, hardware watchpoints of 1/2/4/8 bytes, and WoW64 factory selection for 32-bit targets.
