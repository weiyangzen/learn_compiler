# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/LocalDebugDelegate.cpp

## Purpose
`LocalDebugDelegate.cpp` implements the adapter that forwards `IDebugDelegate` callbacks to a live `ProcessWindows` instance.

## Important APIs/data structures
- Constructor stores an `lldb::ProcessWP` weak pointer.
- `GetProcessPointer` locks the weak pointer and casts the resulting `ProcessSP` to `ProcessWindowsSP`.
- Every callback checks whether the process is still alive before forwarding.
- `OnDebugException` defaults to `ExceptionResult::MaskException` if the process has gone away.

## Control flow
The debugger thread calls delegate methods; the delegate locks the process weak pointer and calls the corresponding `ProcessWindows::On*` method. If the process object no longer exists, notification callbacks become no-ops and exception callbacks are masked.

## Dependencies
The file includes `LocalDebugDelegate.h` and `ProcessWindows.h`. It depends on the `ProcessWindows` callback surface matching `IDebugDelegate`.

## Integration points
This adapter is used by the non-native Windows process plugin path. It allows `DebuggerThread` to remain decoupled from `ProcessWindows` while still delivering local debug events.

## Risks
`std::static_pointer_cast<ProcessWindows>` assumes the weak process always points to a `ProcessWindows`. If this adapter were reused with another `Process` subclass, the cast would be invalid. Masking exceptions after process expiry avoids debugger-thread stalls but could hide late errors during teardown.

## Test/build signals
Build coverage confirms `ProcessWindows` implements the expected callback names. Runtime tests should cover process teardown while the debugger thread is still delivering events, plus normal launch, thread, DLL, and exception forwarding.
