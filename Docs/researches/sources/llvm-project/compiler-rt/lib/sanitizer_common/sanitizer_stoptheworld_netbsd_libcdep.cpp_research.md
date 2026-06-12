# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_netbsd_libcdep.cpp

## Purpose
Implements NetBSD stop-the-world using a tracer process/thread with NetBSD `ptrace` LWP controls.

## Important APIs/Data Structures
- `SuspendedThreadsListNetBSD` stores LWPs/TIDs and returns registers/SP.
- `TracerThreadArgument` packages callback state.
- `ThreadSuspender` uses NetBSD ptrace requests to list, suspend, resume, and kill LWPs.
- `ScopedStackSpaceWithGuard` and `ScopedSetTracerPID` mirror Linux support helpers.

## Control Flow
The tracer enumerates LWPs, attaches/suspends them, retries when the list changes, calls the callback with the suspended list, and resumes threads. Register retrieval uses NetBSD `struct reg` via ptrace and extracts the stack pointer for the target architecture.

## Dependencies
Depends on NetBSD ptrace, LWP status/info structs, wait/signal handling, sanitizer internal process/thread helpers, atomics, and mmap for tracer stack.

## Integration Points
Provides NetBSD support for LeakSanitizer-style stopped-thread stack scanning and sanitizer diagnostics.

## Risks
Like Linux, this is sensitive to ptrace permissions, concurrent thread exit, signal delivery, and tracer failure. NetBSD LWP APIs differ from Linux and require separate maintenance.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. NetBSD runtime tests should cover LWP enumeration, register retrieval, tracer signal handling, and callback/resume behavior.
