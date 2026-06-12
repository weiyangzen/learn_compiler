# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeThreadAIX.h

## Purpose
Declares the native AIX thread type.

## Important APIs/data structures
`NativeThreadAIX`, constructor, `GetName`, `GetState`, `GetStopReason`, watchpoint and hardware breakpoint overrides, `GetProcess`, `GetSiginfo`, and `m_state`.

## Control flow
The thread wraps a native TID, owns state inherited from `NativeThreadProtocol`, and exposes typed access back to `NativeProcessAIX`.

## Dependencies
Depends on `NativeThreadProtocol`, `NativeProcessAIX`, LLDB status and memory-buffer types.

## Integration points
Used by the AIX process backend to represent each traced thread and to host a native register context.

## Risks
The header exposes methods for features the implementation marks unsupported. Consumers must handle empty names and absent siginfo.

## Test/build signals
Compile-time conformance to `NativeThreadProtocol` and thread creation in process launch/attach are the primary signals.
