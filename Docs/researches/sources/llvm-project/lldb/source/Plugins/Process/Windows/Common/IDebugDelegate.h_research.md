# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/IDebugDelegate.h

## Purpose
`IDebugDelegate.h` defines the callback interface between the low-level Windows debug-event thread and higher-level LLDB process implementations.

## Important APIs/data structures
- `IDebugDelegate` is a pure virtual interface with callbacks for process exit, debugger connection, exceptions, thread creation/exit, DLL load/unload, debug strings, and debugger errors.
- `OnDebugException` returns `ExceptionResult`, letting the consumer decide whether to stop in LLDB, mask the exception, or pass it to the debuggee.
- Module callbacks use `ModuleSpec`; thread callbacks use `HostThread`; errors use `Status`.

## Control flow
`DebuggerThread` invokes one callback per relevant Win32 debug event. Most callbacks are notifications, while `OnDebugException` is bidirectional because its result controls `ContinueDebugEvent`.

## Dependencies
The file depends on `ForwardDecl.h`, LLDB forward declarations and type aliases, and standard `std::string`. It forward-declares `Status` and `HostThread` to avoid heavier includes.

## Integration points
`LocalDebugDelegate` adapts this interface to `ProcessWindows`; `NativeDebugDelegate` adapts it to `NativeProcessWindows`. `DebuggerThread` knows only this interface and remains decoupled from the concrete LLDB process class.

## Risks
Callbacks are issued from the debugger thread, so implementors must manage locking and avoid blocking shutdown-sensitive paths. `OnDebugString` exists in the interface, but the current common debugger-thread handler for output-debug-string events does not forward strings.

## Test/build signals
Any new pure virtual method requires updates to both delegate implementations. Runtime coverage should confirm callbacks fire for launch/attach, thread changes, module events, exceptions, and debugger errors.
