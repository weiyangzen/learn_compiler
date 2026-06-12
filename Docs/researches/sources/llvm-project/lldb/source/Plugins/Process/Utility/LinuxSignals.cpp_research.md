# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/LinuxSignals.cpp

## Purpose
`LinuxSignals.cpp` defines Linux-specific signal metadata and signal-code descriptions for LLDB.

## Important APIs/data structures
It implements `LinuxSignals::LinuxSignals` and `LinuxSignals::Reset`. The file uses `ADD_SIGCODE` to register `SIGILL`, `SIGFPE`, `SIGSEGV`, `SIGBUS`, `SIGTRAP`, `SIGSYS`, and Linux real-time signal metadata.

## Control flow
Construction calls `Reset`. On Linux builds, `ADD_SIGCODE` validates system constant values via `static_assert`; on other builds it simply registers the numeric table.

## Dependencies
It depends on `LinuxSignals.h`, `UnixSignals`, optional `<csignal>`, and Linux signal code constants including fallback definitions for newer codes when host headers may not provide them.

## Integration points
Linux native and remote process code use this class for signal stop policy, signal naming, and fault-code rendering.

## Risks
Linux kernel and libc headers evolve; missing or renumbered constants can break compile-time assertions or cause stale diagnostics. Address-printing options must match fault-code semantics.

## Test/build signals
Linux build bots validate constants. Runtime tests should verify signal-code descriptions, real-time signal names, and handling of `SIGTRAP`/`SIGSYS` codes.
