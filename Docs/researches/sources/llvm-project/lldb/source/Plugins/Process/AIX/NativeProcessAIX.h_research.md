# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeProcessAIX.h

## Purpose
Declares the native AIX process implementation and its manager for LLDB's native process protocol.

## Important APIs/data structures
`NativeProcessAIX`, nested `Manager`, `Launch`, `Attach`, `Resume`, `Kill`, `ReadMemory`, `WriteMemory`, breakpoint methods, `GetAuxvData`, `PtraceWrapper`, `SupportHardwareSingleStepping`, and private attach/detach/SIGCHLD helpers.

## Control flow
The manager owns SIGCHLD registration and a set of live AIX process objects. Each process exposes native protocol overrides and calls private helpers for attach, detach, wait-status handling, and signal dispatch.

## Dependencies
Depends on `NativeProcessProtocol`, `NativeProcessSoftwareSingleStep`, AIX/POSIX host support, `ArchSpec`, `MemoryRegionInfo`, and `NativeThreadAIX`.

## Integration points
This header is consumed by the AIX thread and register contexts and by the native-process manager factory used by lldb-server.

## Risks
The API advertises broad native-process behavior while some implementation paths are unsupported. Manager lifetime matters because process destruction unregisters from the manager.

## Test/build signals
Compile-time consistency with `NativeProcessProtocol` and runtime creation through `Manager::Launch` or `Manager::Attach` are the main signals.
