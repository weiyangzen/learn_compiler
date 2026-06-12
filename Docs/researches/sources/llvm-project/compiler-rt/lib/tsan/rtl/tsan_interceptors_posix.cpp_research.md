# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors_posix.cpp

## Purpose
This is the central POSIX/libc interceptor implementation for TSan. It maps pthreads, allocation, file descriptors, signals, process creation, dynamic loading, syscalls, and common libc operations into TSan's thread, synchronization, shadow-memory, and reporting models.

## Important APIs/Data Structures
Important classes and structs include `ScopedInterceptor`, `BlockingCall`, `InterceptorContext`, `ThreadSignalContext`, `SignalDesc`, `AtExitCtx`, `ThreadParam`, `JmpBuf`, and the test-only barrier state. Intercepted APIs include malloc-family functions, `pthread_create/join/detach/exit`, mutex/cond/rwlock/spin/barrier/once functions, file and socket APIs, epoll, signal installation and delivery, `fork/vfork/clone`, `dl_iterate_phdr`, TLS lookup, and sanitizer_common syscall hooks.

## Control Flow
Interceptors enter through `SCOPED_TSAN_INTERCEPTOR` or raw scoped variants, lazily initialize thread state, optionally ignore accesses from ignored libraries, model memory/synchronization side effects, call the real function, then update TSan state from the result. Thread creation wraps the user callback with `__tsan_thread_start_func` and synchronizes parent-child startup. Blocking calls mark the thread as blocking so pending signals can be handled. `InitializeInterceptors` constructs global interceptor state, installs common and platform interceptors, registers `atexit` and `pthread_atfork` callbacks, creates thread-finalization keys, and initializes fd tracking.

## Dependencies
Dependencies include sanitizer_common interception, allocator, platform, syscall, signal, TLS, and vector utilities plus TSan modules for fd tracking, flags, adaptive delay, memory management, platform layout, RTL state, and suppressions.

## Integration Points
This file is the runtime boundary between uninstrumented system libraries and TSan. It feeds `ThreadCreate`, `ThreadJoin`, mutex operations, `Fd*` operations, `MemoryAccessRange`, `MemoryRangeImitateWriteOrResetRange`, `UnmapShadow`, `Acquire/Release`, `Fork*`, and report generation.

## Risks
The file is highly ABI- and libc-version-sensitive, especially for glibc symbol versions, pthread condition variables, TLS, signal behavior, and platform aliases. Reentrancy during malloc, symbolization, signal handling, fork, and thread teardown is risky. Missing an interceptor can produce false positives or false negatives; over-modeling can hide real races.

## Test/Build Signals
Signals include platform matrix builds for Linux, Android, FreeBSD, NetBSD, and Apple; glibc-versioned interception tests; pthread synchronization tests; signal-delivery tests; fork/clone tests; fd synchronization tests; allocator interception tests; and lit tests using `__tsan_testonly_barrier_*`.
