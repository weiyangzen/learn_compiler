# Research: sources/llvm-project/lldb/include/lldb/Host/HostProcess.h

## Purpose
Declares `HostProcess`, the public host-side process handle wrapper around `HostNativeProcess`.

## Important APIs/Data Structures
`HostProcess` constructors, validity checks, process ID access, `Terminate`, `GetMainModule`, and native-handle accessors.

## Control Flow
Launch or monitoring code returns a `HostProcess`; callers query validity/PID, optionally terminate the process, or ask for main module information. Platform-specific work is delegated to the native process member.

## Dependencies
Uses `HostNativeProcess`, `FileSpec`, `Status`, and LLDB pid/private types.

## Integration Points
Returned by process launchers and used by host/process management layers before or outside a full LLDB `Process` plugin.

## Risks
Wrapper validity depends on native handle state and process lifetime. Termination semantics may be asynchronous or platform-specific.

## Test/Build Signals
Tests should cover invalid/default handles, PID retrieval, termination status, and main-module lookup where supported.
