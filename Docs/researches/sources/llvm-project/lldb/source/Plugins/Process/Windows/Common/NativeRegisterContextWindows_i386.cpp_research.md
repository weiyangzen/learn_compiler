# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_i386.cpp

## Purpose
`NativeRegisterContextWindows_i386.cpp` implements native 32-bit x86 register access for Windows hosts.

## Important APIs/data structures
- The file is compiled only for i386 builds.
- Register sets expose i386 general-purpose registers.
- `GetThreadContextHelper` and `SetThreadContextHelper` wrap `GetThreadContext` and `SetThreadContext` on native `CONTEXT`.
- GPR helpers map LLDB i386 register numbers to `Eax`, `Ebx`, `Ecx`, `Edx`, `Edi`, `Esi`, `Ebp`, `Esp`, `Eip`, `EFlags`, and segment registers.
- DR helpers map `dr0`-`dr7`; DR4 and DR5 are rejected as obsolete.

## Control flow
The i386 factory returns this class. `ReadRegister` and `WriteRegister` validate the `RegisterInfo`, reject internal-only registers, then dispatch to GPR or debug-register helpers. All-register operations copy the full `CONTEXT`. Watchpoint setup finds a vacant DR slot, clears stale state, encodes access and size bits in DR7, and writes the watched address to DR0-DR3.

## Dependencies
The implementation depends on `RegisterContextWindows_i386`, i386 LLDB register enums, `NativeThreadWindows`, Win32 context APIs, `HostInfo`, `RegisterValue`, and Windows register logging.

## Integration points
`NativeThreadWindows` uses this context on 32-bit x86 Windows. `NativeProcessWindows` relies on its debug-register methods to classify and report hardware watchpoint stops.

## Risks
Only 1, 2, and 4 byte watchpoints are supported. FPR/SSE registers are not exposed in the register sets here. Debug-register bit manipulation must stay aligned with x86 hardware semantics; mistakes can leave watchpoints enabled or misreported.

## Test/build signals
Tests on 32-bit Windows should cover GPR reads/writes, all-register save/restore, single-step via EFlags, software breakpoint PC adjustment, hardware watchpoints, and invalid DR4/DR5 reads/writes.
