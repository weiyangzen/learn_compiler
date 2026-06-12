# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeProcessFreeBSD.h

## Purpose
Declares LLDB's native FreeBSD process implementation.

## Important APIs/data structures
`NativeProcessFreeBSD`, nested `Manager`, `GetSupportedExtensions`, process-control overrides, memory region/read/write methods, breakpoint support, loaded-module helpers, `GetAuxvData`, static `PtraceWrapper`, `SaveCore`, thread-management helpers, monitor handlers, `SetupTrace`, and `ReinitializeThreads`.

## Control flow
The manager creates or attaches native processes. Each process stores architecture, main loop, SIGCHLD handle, and feature flags, then uses private monitor helpers to turn ptrace events into LLDB process/thread state.

## Dependencies
Depends on `NativeProcessELF`, software single-step support, `MemoryRegionInfo`, `ArchSpec`, `FileSpec`, and `NativeThreadFreeBSD`.

## Integration points
Used by lldb-server's native process manager and by FreeBSD register contexts for ptrace operations.

## Risks
The header exposes many lifecycle paths that must maintain thread-list and signal-handler invariants. `PtraceWrapper` is a shared low-level dependency for register contexts.

## Test/build signals
Compile-time conformance to `NativeProcessELF` and runtime construction through manager launch/attach are the main signals.
