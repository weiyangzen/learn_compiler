# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeThreadAIX.cpp

## Purpose
Implements AIX native thread objects used by the native AIX process backend.

## Important APIs/data structures
`NativeThreadAIX`, `GetName`, `GetState`, `GetStopReason`, watchpoint and hardware breakpoint methods, `GetProcess`, and `GetSiginfo`.

## Control flow
Construction creates an architecture-appropriate AIX register context through the factory and starts the thread in stopped state. State and process accessors return local cached data; watchpoint/hardware breakpoint and siginfo operations currently return unsupported or no data.

## Dependencies
Depends on `NativeProcessAIX`, `NativeRegisterContextAIX`, `NativeThreadProtocol`, and LLDB stop-info/status abstractions.

## Integration points
Provides thread-level register access and state reporting to `NativeProcessAIX` and LLDB's native protocol.

## Risks
Stop reasons are not populated, thread names are empty, and debug-resource operations are unsupported, limiting debugger fidelity on AIX.

## Test/build signals
Thread creation during launch/attach and successful register context construction are the main signals.
