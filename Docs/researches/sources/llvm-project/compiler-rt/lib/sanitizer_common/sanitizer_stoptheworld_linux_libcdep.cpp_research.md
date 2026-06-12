# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stoptheworld_linux_libcdep.cpp

## Purpose
Implements Linux stop-the-world by creating a tracer task that attaches to every thread with `ptrace`, runs a callback, and detaches.

## Important APIs/Data Structures
- `SuspendedThreadsListLinux` stores suspended TIDs and retrieves registers/SP.
- `TracerThreadArgument` passes callback, synchronization, done flag, and parent PID.
- `ThreadSuspender` lists, attaches, resumes, or kills threads.
- `ScopedStackSpaceWithGuard`, `StopTheWorldScope`, and `ScopedSetTracerPID` manage tracer stack, dumpability, and logging integration.

## Control Flow
`StopTheWorld` probes ptrace availability, makes the process dumpable if needed, blocks async signals, clones a tracer with shared VM/files, grants `PR_SET_PTRACER`, then spins until the tracer marks done and waits for it. The tracer sets death signal, waits for parent setup, installs handlers for synchronous signals, attaches to all listed threads with retries, invokes the callback with the suspended list, detaches threads, and exits. Register retrieval uses `PTRACE_GETREGSET` or `PTRACE_GETREGS` depending on architecture and fills SP from the native register struct.

## Dependencies
Depends on Linux clone/ptrace/wait/prctl/signal syscalls, architecture register structs, sanitizer thread listing, internal syscall wrappers, atomics, mutexes, and flags.

## Integration Points
LeakSanitizer stack scanning uses this to inspect all threads. Logging code checks tracer PID globals so tracer output goes to the parent log. `SuspendedThreadsList` register data feeds conservative root scanning.

## Risks
Seccomp, Yama ptrace restrictions, non-dumpable processes, dead threads, and signal races can all affect suspension. The tracer shares address space and errno but lacks normal TLS, so libc calls are avoided. Architecture register layout and extra regsets are delicate. Callback misuse can deadlock or crash suspended processes.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Linux tests should cover multiple architectures, ptrace-blocked environments, threads exiting during attach, signal forwarding, register/SP retrieval, and leak checks under `log_path`.
