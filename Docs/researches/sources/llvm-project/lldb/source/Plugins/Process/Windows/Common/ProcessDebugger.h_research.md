# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ProcessDebugger.h

## Purpose
`ProcessDebugger.h` declares the shared base class and session-data container for Windows process debugging.

## Important APIs/data structures
- `ProcessWindowsData` owns per-session state: launch error, `DebuggerThreadSP`, initial-stop event, initial-stop flag, stop-at-entry flag, and thread bookkeeping containers.
- `ProcessDebugger` declares virtual debug-event handlers and protected lifecycle/memory helpers.
- Shared state includes `llvm::sys::Mutex m_mutex` and `std::unique_ptr<ProcessWindowsData> m_session_data`.

## Control flow
Derived process classes call protected launch/attach/detach/destroy/halt/memory helpers. Debugger callbacks enter virtual `On*` methods, allowing derived classes to extend default initial-stop behavior.

## Dependencies
The header depends on Win32 handles, LLDB `Status`, LLDB type declarations, LLVM mutex, `ForwardDecl.h`, and standard map/set containers.

## Integration points
`NativeProcessWindows` derives from this class. The local Windows process implementation also uses the same common process-debugging substrate. `DebuggerThread` is stored in `ProcessWindowsData` and accessed by helper methods.

## Risks
Session data includes legacy or unused-looking thread containers, so readers must confirm current ownership before extending. The raw Win32 event handle in `ProcessWindowsData` requires correct destruction and should not be copied. Derived classes must respect the locking model around `m_mutex`.

## Test/build signals
Build signals come from derived class overrides and users of protected helpers. Runtime signals include correct initial-stop synchronization, event callback ordering, session cleanup, and memory operations under concurrent debugger-thread callbacks.
