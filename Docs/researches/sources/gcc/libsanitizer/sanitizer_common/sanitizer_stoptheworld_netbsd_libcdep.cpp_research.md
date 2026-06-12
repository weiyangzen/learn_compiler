# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_netbsd_libcdep.cpp

## Purpose
This file implements the NetBSD stop-the-world backend, modeled after the Linux design but adapted to NetBSD ptrace and LWP enumeration APIs. It suspends the process, enumerates LWPs, runs the callback, and resumes or kills the process depending on failure mode.

## Important APIs/Data Structures
Important types are `SuspendedThreadsListNetBSD`, `TracerThreadArgument`, `ThreadSuspender`, `ScopedStackSpaceWithGuard`, and `ScopedSetTracerPID`. Core functions include `StopTheWorld`, `TracerThread`, `SuspendAllThreads`, `ResumeAllThreads`, `KillAllThreads`, and `GetRegistersAndSP`.

## Control Flow
`StopTheWorld` prepares a guarded stack, blocks async signals, clones a tracer thread, then spin-waits on a shared `done` flag before reaping the tracer. Inside the tracer, `PT_ATTACH` stops the process, `PT_LWPNEXT`/`PT_LWPINFO` enumerate LWPs into `SuspendedThreadsListNetBSD`, the callback runs, and finally the process is detached or killed depending on how the tracer exits.

## Dependencies
It depends on NetBSD ptrace headers, machine register definitions, sanitizer Linux-style support utilities, and common signal/thread wrappers. Register capture uses `PT_GETREGS` plus `PTRACE_REG_SP`.

## Integration Points
This backend fills the same shared `StopTheWorld` contract as Linux and feeds later stack walking through returned SP and register buffers. It also shares the tracer-PID logging mechanism with the Linux design.

## Risks
Because NetBSD attaches to the process rather than each thread separately, failure semantics differ from Linux and may be easier to misunderstand. As on Linux, the tracer shares address space without normal pthread/TLS setup, so the code avoids libc and depends on careful signal handling.

## Test/Build Signals
It builds only for `SANITIZER_NETBSD`. Runtime tests should confirm that LWP enumeration is complete, register capture works for suspended LWPs, and detach paths do not strand the target process.
