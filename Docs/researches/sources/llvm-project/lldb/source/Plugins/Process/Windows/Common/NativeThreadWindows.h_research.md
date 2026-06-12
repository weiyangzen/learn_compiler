# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeThreadWindows.h

## Purpose
`NativeThreadWindows.h` declares the Windows implementation of `NativeThreadProtocol`.

## Important APIs/data structures
- `NativeThreadWindows` stores thread state, name, stop info, stop description, a `NativeRegisterContextWindows` unique pointer, watchpoint and hardware-breakpoint index maps, and the `HostThread`.
- Public APIs include `DoStop`, `DoResume`, `GetName`, `GetState`, `GetRegisterContext`, `GetStopReason`, watchpoint methods, hardware breakpoint methods, `SetStopReason`, and `GetHostThread`.
- `IndexMap` caches target addresses to register-context slot indices.

## Control flow
The process layer constructs a thread object when Windows reports thread creation. Later process operations call `DoStop`/`DoResume`, while LLDB clients query stop reason and register context through the native-thread protocol.

## Dependencies
The header depends on `HostThread`, `NativeThreadProtocol`, LLDB private forward declarations, and `NativeRegisterContextWindows`.

## Integration points
`NativeProcessWindows` owns instances and accesses them through `GetThreadByID`. Register-context subclasses use `GetHostThread` to reach the Win32 thread handle.

## Risks
The initial state is `eStateInvalid`, so callers must establish state through stop/resume or stop-reason paths. Hardware breakpoint maps are present, but the implementation currently returns unimplemented errors for hardware breakpoints.

## Test/build signals
Compile-time compatibility with `NativeThreadProtocol` catches interface changes. Runtime tests should check thread naming, thread lifecycle, stop reason transport, register context access, and watchpoint index cache behavior.
