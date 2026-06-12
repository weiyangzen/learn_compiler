# Research: sources/gcc/libsanitizer/tsan/tsan_interceptors_posix.cpp

## Purpose
This file is the main POSIX interception layer for ThreadSanitizer. It wraps libc, pthread, signal, mapping, file-descriptor, process-control, and miscellaneous runtime APIs so real-world synchronization and memory effects become visible to the TSan runtime.

## Important APIs/Data Structures
- Global interceptor state: `InterceptorContext`, `libignore`, per-signal `sigactions`, `AtExitStack`, and the thread-finalization key.
- Signal support: `SignalDesc`, `ThreadSignalContext`, `SigCtx`, `sighandler`, `ProcessPendingSignalsImpl`, and `CallUserSignalHandler`.
- RAII helpers: `ScopedInterceptor`, `BlockingCall`, `ScopedSyscall`, `DlsymAlloc`.
- Thread lifecycle structures: `ThreadParam` and `__tsan_thread_start_func`.
- Interceptor families include:
- Memory/allocator and mapping wrappers such as `malloc`, `calloc`, `realloc`, `free`, `mmap`, `munmap`, `posix_memalign`, `valloc`, `pvalloc`.
- Synchronization wrappers for `pthread_create/join/detach/exit`, condition variables, mutexes, spin locks, rwlocks, barriers, and `pthread_once`.
- Signal and process wrappers for `raise`, `kill`, `pthread_kill`, `fork`, `vfork`, `clone`, and signal-mask APIs.
- FD and I/O related wrappers for `open`, `close`, `socket`, `pipe`, `epoll`, `eventfd`, `signalfd`, and similar calls.
- Initialization entry point `InitializeInterceptors`.

## Control Flow
- `InitializeInterceptors` constructs global interceptor state, installs common/signal/setjmp interceptors, registers every supported wrapper, sets finalization hooks, and initializes FD tracking.
- Every wrapped call typically enters through `ScopedInterceptor`, which lazily initializes the runtime, establishes `FuncEntry`/`FuncExit`, and optionally suppresses accesses from ignored libraries.
- Blocking operations use `BlockingCall` so pending signals can be handled asynchronously without corrupting regular interceptor state.
- Thread creation wraps `pthread_create` with a startup trampoline that initializes `ThreadState`, creates/wires a `Processor`, and synchronizes `ThreadCreate` and `ThreadStart`.
- Condition variables and lock APIs surround real pthread calls with `MutexPre*`, `MutexPost*`, `MutexUnlock`, `Acquire`, or `Release` runtime events.
- Signal delivery distinguishes synchronous and deferred cases: synchronous or blocking-context signals are handled immediately, while ordinary async signals are queued in `ThreadSignalContext` and drained later.
- Mapping and allocation wrappers validate addresses, update FD metadata when needed, and reset or unmap TSan shadow state alongside the real OS mapping changes.

## Dependencies
- Extensive sanitizer-common interception, platform, signal, TLS, allocator, and vector support.
- TSan runtime components from `tsan_rtl.h`, `tsan_platform.h`, `tsan_fd.h`, `tsan_mman.h`, `tsan_interface.h`, and `tsan_suppressions.h`.

## Integration Points
- This file is the main bridge from uninstrumented libc/pthread behavior into the race detector.
- It coordinates with the allocator layer (`tsan_mman.cpp`), file-descriptor tracker (`tsan_fd.h`), suppressions, reporting, and platform-specific signal/install code.
- The exported `__tsan_testonly_barrier_*` helpers provide test-only synchronization that avoids observable user-level synchronization noise.

## Risks
- This is one of the highest-risk files in the runtime: it mixes platform ABIs, reentrancy, signals, blocking regions, fork behavior, and synchronization modeling.
- Many behaviors are platform-guarded (`SANITIZER_LINUX`, `SANITIZER_APPLE`, `SANITIZER_NETBSD`, `SANITIZER_FREEBSD`, glibc version checks), so one platform can silently diverge from another.
- Incorrect ignore-region handling or signal deferral logic can cause deadlocks, missed synchronization, or false reports.
- Interceptor registration order matters, especially for `__tls_get_addr` and finalization hooks.

## Test/Build Signals
- The file includes explicit comments about historical failures and platform quirks, which is a strong indicator that regression tests exist or are needed around those edge cases.
- The presence of test-only barrier exports and Java-like synchronization wrappers elsewhere suggests this file underpins many lit/integration tests even though they are not defined here.
- Versioned glibc interception and optional alias interception show that symbol-resolution behavior is part of the intended compatibility matrix.

