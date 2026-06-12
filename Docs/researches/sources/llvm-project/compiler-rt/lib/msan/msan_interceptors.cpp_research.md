# Research: sources/llvm-project/compiler-rt/lib/msan/msan_interceptors.cpp

## Purpose
Implements MSan interceptors for libc, pthread, dynamic loader, signal, syscall, memory intrinsic, allocation, and sanitizer common APIs so real library calls preserve or validate MSan shadow/origin state.

## Important APIs/Data Structures
Key utilities include `InterceptorScope`, `DlsymAlloc`, `ENSURE_MSAN_INITED`, `CHECK_UNPOISONED*`, `MSanInterceptorContext`, signal wrapper state `sigactions`, and the placement-constructed `InterceptorContext` for atexit records. Important exported APIs implemented here include `__msan_allocated_memory`, `__msan_copy_shadow`, destructor callbacks, `__msan_unpoison`, `__msan_poison`, `__msan_poison_stack`, `__msan_clear_and_unpoison`, `__msan_memcpy`, `__msan_memset`, `__msan_memmove`, `__msan_unpoison_string`, and `InitializeInterceptors`.

## Control Flow
Most interceptors initialize MSan if needed, call the real function, then check input shadow or unpoison output ranges. Allocation interceptors route to `msan_malloc` family, with `DlsymAlloc` handling early dlsym allocations. String and memory-copy interceptors propagate shadow/origin through `CopyShadowAndOrigin` or `MoveShadowAndOrigin`. Pthread creation wraps the user callback in `MsanThreadStartFunc` to set current thread state. Signal registration can replace handlers with MSan wrappers that unpoison signal arguments and restore TLS state. `InitializeInterceptors` registers common, signal, libc, pthread, dl, and platform-specific interceptors.

## Dependencies
Depends on interception support, MSan allocator/origin/poison/report/thread/dl helpers, sanitizer_common interceptors, syscalls, platform limits, atomics, errno, dlsym allocator, vectors, and platform-specific feature macros.

## Integration Points
This file is the main boundary between instrumented code and uninstrumented system libraries. It feeds allocator calls into `msan_allocator.cpp`, thread creation into `msan_thread.cpp`, dl metadata into `msan_dl.cpp`, report paths into `msan_report.cpp`, and common interceptor behavior through sanitizer_common include files.

## Risks
Interceptor correctness is fragile: outputs must be unpoisoned, inputs must be checked without recursive false positives, and early initialization must avoid allocator/TSD dependencies. Signal wrappers must be async-signal-aware. Missing an interceptor can leave valid libc outputs poisoned or allow poisoned inputs to escape undetected.

## Test/Build Signals
MSan unit and integration tests exercise allocations, strings, pthreads, signals, dl APIs, syscalls, and common interceptors. Build signal includes successful compilation of sanitizer_common interceptor includes under MSan macro definitions.
