# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld.h

## Purpose
Declares the cross-platform interface for suspending all other threads in the current process and running a callback over their contexts.

## Important APIs/Data Structures
- `PtraceRegistersStatus` reports register availability/fatality.
- `SuspendedThreadsList` exposes thread count, thread IDs, and register/SP retrieval.
- `StopTheWorldCallback` receives the suspended-thread list and user argument.
- `StopTheWorld` is the platform entry point.

## Control Flow
Platform implementations suspend threads, construct a `SuspendedThreadsList`, invoke the callback, and resume threads before returning.

## Dependencies
Depends on sanitizer common/internal definitions and platform implementations for Linux, macOS, NetBSD, Windows, and Fuchsia.

## Integration Points
LeakSanitizer and other runtime components use this to inspect stacks/registers of all threads while mutator execution is stopped.

## Risks
The callback is heavily constrained: no libc calls, no exit, and no concurrent `StopTheWorld` calls. Register retrieval may be unavailable per thread.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Stop-the-world tests should verify callbacks see other threads, threads resume, and register/SP retrieval statuses are handled.
