# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/DebuggerThread.h

## Purpose
`DebuggerThread.h` declares the class that owns a single Windows debugging session's event thread. It defines the public launch, attach, stop, and exception-continuation API used by higher-level Windows process implementations.

## Important APIs/data structures
- `DebuggerThread` inherits `std::enable_shared_from_this` because its launched thread keeps the object alive while the thread routine runs.
- Public APIs are `DebugLaunch`, `DebugAttach`, `StopDebugging`, `ContinueAsyncException`, `GetProcess`, `GetMainThread`, and `GetActiveException`.
- Private handlers mirror Win32 event types: exception, create/exit thread, create/exit process, load/unload DLL, output debug string, and RIP.
- Session state includes `DebugDelegateSP`, `HostProcess`, `HostThread`, image file handle, active exception, a `Predicate<ExceptionResult>`, shutdown/detach atomics, and an exit event handle.

## Control flow
Callers construct the object with a delegate, call launch or attach, then interact indirectly through callbacks. When the process stops on an exception, clients can inspect the weak active exception and later unblock the loop through `ContinueAsyncException`. `StopDebugging` drives either termination or detach and waits for `m_debugging_ended_event`.

## Dependencies
The header depends on `ForwardDecl.h`, LLDB host process/thread abstractions, Win32 type definitions, `Predicate`, atomics, and shared pointers.

## Integration points
`ProcessDebugger` allocates `DebuggerThread` into `ProcessWindowsData`. `NativeProcessWindows` uses `GetActiveException` and `ContinueAsyncException` to continue debug events after native resume. Delegate implementations translate this low-level event stream into either local `ProcessWindows` behavior or native protocol behavior.

## Risks
The class exposes process and thread wrappers by value, so handle ownership conventions from `DebuggerThread.cpp` are important. `GetActiveException` returns a weak pointer; consumers must tolerate expiry. Detach and shutdown state are split across atomics and a non-atomic `m_detached`, so assumptions about which thread mutates each field matter.

## Test/build signals
Header compatibility is tested by building Windows process plugin users. Behavioral coverage should include launch, attach, detach, kill, breakpoint stop/resume, and pending-exception continuation paths.
