# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows.cpp

## Purpose
`NativeRegisterContextWindows.cpp` provides the shared helper implementation for Windows native register contexts.

## Important APIs/data structures
- `NativeRegisterContextWindows::GetThreadHandle` downcasts the owning native thread to `NativeThreadWindows` and returns the underlying Win32 thread handle.
- The architecture-specific factory is declared in the base header but implemented in architecture-specific translation units.

## Control flow
Architecture-specific register contexts call `GetThreadHandle` before `GetThreadContext`, `SetThreadContext`, `Wow64GetThreadContext`, or architecture-specific debug-register operations.

## Dependencies
The file depends on `NativeRegisterContextWindows.h`, `NativeThreadWindows.h`, LLDB host thread wrappers, Win32 thread handle types, and logging headers.

## Integration points
Every Windows register-context implementation inherits this helper. It connects `NativeThreadProtocol` ownership to the real host thread handle stored by `NativeThreadWindows`.

## Risks
The helper uses `static_cast<NativeThreadWindows *>`, so the base class must only be used with `NativeThreadWindows`. If another Windows-like native thread class were introduced, this helper would need adjustment.

## Test/build signals
Any register read/write, single-step, or watchpoint test exercises this helper indirectly. Build coverage must include exactly one architecture-specific factory definition for the current target.
