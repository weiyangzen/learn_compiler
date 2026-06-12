# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_win.cpp

## Purpose
This file implements stop-the-world on Windows by creating a helper thread, snapshotting all threads in the current process, suspending them, running a callback, and then resuming them. It is the Windows counterpart to ptrace- or Mach-based Unix backends.

## Important APIs/Data Structures
`SuspendedThreadsListWindows` stores thread handles and ids and implements `GetRegistersAndSP`, `GetThreadID`, and `ThreadCount`. `RunThreadArgs`, `RunThread`, and `StopTheWorld` form the execution path, while `SP_REG` abstracts the stack-pointer field across Windows architectures.

## Control Flow
`StopTheWorld` starts `RunThread` with `CreateThread` and waits for it. `RunThread` repeatedly snapshots the global thread list with `CreateToolhelp32Snapshot`, skips its own thread and other processes, opens and suspends each newly discovered thread, loops until no new threads appear, invokes the callback, then resumes and closes every suspended thread handle.

## Dependencies
It depends on Win32 thread and context APIs, `tlhelp32.h`, and common sanitizer vector/check helpers. Register capture uses `GetThreadContext` with `CONTEXT_ALL`.

## Integration Points
This backend satisfies the shared stop-the-world API for Windows sanitizers and provides stack pointers needed by later stack-walking code. The repeated snapshot loop is the mechanism that approximates a stable all-thread suspension boundary.

## Risks
Thread creation races are handled heuristically by repeated snapshots, but there is still a moving-target problem around system scheduling and thread lifetimes. Failing to suspend a thread logs and continues, so callbacks may occasionally inspect an incomplete thread set.

## Test/Build Signals
It builds only on `SANITIZER_WINDOWS`. Runtime tests should cover thread-heavy processes, context extraction on each supported architecture, and proper cleanup of thread handles after resumption.
