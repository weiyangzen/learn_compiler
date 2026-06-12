# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/LocalDebugDelegate.h

## Purpose
`LocalDebugDelegate.h` declares the adapter that connects `DebuggerThread`'s generic delegate interface to `ProcessWindows`.

## Important APIs/data structures
- `LocalDebugDelegate` derives from `IDebugDelegate`.
- It stores `lldb::ProcessWP m_process` rather than a direct raw pointer.
- It overrides all debug-event callbacks declared by `IDebugDelegate`.
- `ProcessWindowsSP` is declared as a shared pointer alias for the concrete process class.

## Control flow
The header expresses a one-to-one forwarding model: each debug-event callback has a matching `ProcessWindows` callback in the implementation. `GetProcessPointer` is the private lifetime gate.

## Dependencies
The header includes `IDebugDelegate.h` and LLDB forward declarations. It avoids including `ProcessWindows.h`, reducing compile-time coupling.

## Integration points
`LocalDebugDelegate` is constructed for local Windows debugging sessions and passed as `DebugDelegateSP` to `ProcessDebugger::LaunchProcess` or `AttachProcess`.

## Risks
The adapter pattern depends on `ProcessWindows` staying API-compatible with `IDebugDelegate`. The weak pointer avoids ownership cycles but means callbacks can be dropped if the process is destroyed before the debugger thread has fully stopped.

## Test/build signals
Compile-time override checks catch interface drift. Runtime tests should include local process launch/attach and destruction paths where callbacks arrive during process shutdown.
