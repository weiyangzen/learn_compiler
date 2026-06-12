# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld_linux_libcdep.cpp

## Purpose
This file implements Linux stop-the-world by spawning a tracer task that ptrace-attaches to every thread in the process, runs a callback while they are suspended, then detaches them. It is the most feature-complete backend in this subset and exposes register snapshots for multiple architectures.

## Important APIs/Data Structures
Core types are `SuspendedThreadsListLinux`, `TracerThreadArgument`, `ThreadSuspender`, `ScopedStackSpaceWithGuard`, `StopTheWorldScope`, and `ScopedSetTracerPID`. Important functions include `StopTheWorld`, `TestPTrace`, `TracerThread`, `SuspendAllThreads`, `ResumeAllThreads`, `KillAllThreads`, and `SuspendedThreadsListLinux::GetRegistersAndSP`.

## Control Flow
`StopTheWorld` optionally probes ptrace availability, temporarily makes the process dumpable, blocks async signals, allocates a guarded stack, and clones a tracer task sharing VM but not TLS. The tracer installs sync-signal handlers, enumerates threads through `ThreadLister`, ptrace-attaches and waits for each one to stop, runs the user callback over `SuspendedThreadsListLinux`, detaches/resumes all threads, sets `done`, and exits; the parent spin-waits on `done` before reaping the tracer.

## Dependencies
It depends on Linux ptrace, clone, prctl, waitpid, signal, and register-set APIs, plus sanitizer Linux support classes such as `ThreadLister`, signal wrappers, and thread-start helpers. Architecture-specific register extraction depends on `user_regs_struct`, `PTRACE_GETREGSET`, and related per-arch definitions.

## Integration Points
Leak detection and any code needing suspended-thread stacks use this backend through the shared `StopTheWorld` API. Logging also integrates through `stoptheworld_tracer_pid` so tracer output writes to the parent's configured log sink.

## Risks
This implementation is deliberately hostile to libc use because the tracer shares address space and errno but lacks proper TLS setup. Seccomp or ptrace policy can block the whole mechanism, synchronous signals in the tracer have custom fatal handling, and child-after-clone synchronization relies on spin loops and shared-memory flags instead of normal pthread primitives.

## Test/Build Signals
The build is highly architecture- and Linux-specific. Runtime signals include successful ptrace probing, correct thread counts, valid stack pointers from `GetRegistersAndSP`, and no hangs under seccomp, heavy threading, or signal delivery.
