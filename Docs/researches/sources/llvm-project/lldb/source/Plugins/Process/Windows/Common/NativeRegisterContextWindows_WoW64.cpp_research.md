# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows_WoW64.cpp

## Purpose
`NativeRegisterContextWindows_WoW64.cpp` implements a 32-bit x86 register context for WoW64 debuggees running under a 64-bit Windows host.

## Important APIs/data structures
- The implementation is compiled only for x86_64 hosts.
- It uses `WOW64_CONTEXT` rather than native `CONTEXT`.
- `GetWoW64ThreadContextHelper` and `SetWoW64ThreadContextHelper` wrap `Wow64GetThreadContext` and `Wow64SetThreadContext`.
- Register sets expose i386 general-purpose registers only.
- Debug-register helpers read and write WoW64 DR0-DR7 values for hardware watchpoints.

## Control flow
The x86_64 factory selects this class when the target architecture has a 4-byte address size. Register reads and writes map LLDB i386 register numbers to fields in `WOW64_CONTEXT`. All-register save/restore serializes the raw `WOW64_CONTEXT`. Watchpoint operations find a vacant DR slot, clear stale bits, program DR7 control bits, and write the address to DR0-DR3.

## Dependencies
The file depends on the i386 Windows register-info provider, `NativeThreadWindows`, Win32 WoW64 context APIs, LLDB register enums, register values, and Windows process logging.

## Integration points
`NativeThreadWindows` creates this context for 32-bit targets on a 64-bit host. `NativeProcessWindows` uses it indirectly for stepping, register access, and watchpoint hit classification in WoW64 processes.

## Risks
The debug-register context flag uses `CONTEXT_DEBUG_REGISTERS` rather than a `WOW64_CONTEXT_*` constant, which depends on Windows header compatibility. Only 1, 2, and 4 byte watchpoints are accepted, matching i386 constraints. FPR/SSE registers are not exposed here, so register coverage is narrower than native x86_64.

## Test/build signals
Tests require a 64-bit Windows host debugging a 32-bit target. Signals include correct i386 register reads/writes, all-register save/restore with `WOW64_CONTEXT`, single-step through flags, and hardware watchpoints in WoW64 processes.
