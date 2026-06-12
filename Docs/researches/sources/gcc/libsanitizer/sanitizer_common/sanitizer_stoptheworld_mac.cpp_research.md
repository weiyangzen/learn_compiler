# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_mac.cpp

## Purpose
This file implements stop-the-world on Apple platforms by launching a helper pthread, suspending all other Mach threads, running the callback, and then resuming them. It provides register extraction for x86_64, i386, and arm64 Mach thread states.

## Important APIs/Data Structures
`SuspendedThreadInfo` stores a sanitizer `ThreadID` and Mach `thread_t`. `SuspendedThreadsListMac` implements `GetThreadID`, `GetThread`, `ThreadCount`, `Append`, and `GetRegistersAndSP`; `RunThread` and `StopTheWorld` are the execution entry points.

## Control Flow
`StopTheWorld` starts `RunThread` on a new pthread and waits for it to complete. `RunThread` calls `task_threads`, skips its own Mach thread, suspends every other thread, records them in `SuspendedThreadsListMac`, invokes the user callback, and then resumes each suspended thread before returning.

## Dependencies
It depends on Mach task/thread APIs, `pthread`, and architecture-specific Mach thread-state structures. It also uses sanitizer thread-start wrappers and common vector/memory helpers.

## Integration Points
This backend satisfies the shared `StopTheWorld` API on Apple when slow unwinding or leak-style inspection needs suspended threads. `GetRegistersAndSP` provides stack pointers adjusted for the 128-byte redzone on 64-bit targets, which later stack-walking code relies on.

## Risks
The implementation does not check for races with threads created after `task_threads` returns, so it may miss very new threads. Failures from `thread_info` or `thread_get_state` downgrade or abort register availability, and Mach thread suspension itself is a coarse primitive with platform-specific semantics.

## Test/Build Signals
This file only builds on specific Apple architectures. Runtime validation should cover correct suspension/resumption, stable thread-id collection, and usable register/SP extraction across x86_64 and arm64.
