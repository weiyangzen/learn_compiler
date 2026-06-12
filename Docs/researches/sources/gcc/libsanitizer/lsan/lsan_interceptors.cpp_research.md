# Research: sources/gcc/libsanitizer/lsan/lsan_interceptors.cpp

## Purpose
This file is the standalone LSan interception layer. It overrides allocation APIs, C++ new/delete, thread-creation APIs, several process-exit hooks, and selected libc utilities so user allocations and thread lifecycles flow through LeakSanitizer.

## Important APIs/data structures
- `DlsymAlloc` is a bootstrap allocator wrapper used while initialization is still running.
- The `INTERCEPTOR(...)` families cover `malloc`/`free` variants, alignment APIs, `pthread_*`, `_exit`, `atexit`, `__cxa_atexit`, and platform-specific exits.
- `ThreadStartFunc<Detached>` bridges `pthread_create` to `ThreadCreate`, `ThreadStart`, and `ThreadArgRetval` bookkeeping.
- `InitializeInterceptors()` installs all enabled interceptors and creates the thread-finalization key when needed.

## Control flow
Normal allocation interceptors call `ENSURE_LSAN_INITED`, capture a stack trace, and forward to `lsan_malloc`/`lsan_free` variants. During early initialization, `DlsymAlloc::Use()` routes allocations through the internal allocator and registers them as temporary root regions. `pthread_create` computes detach state, adjusts the stack size, suppresses allocator noise inside the real call, and arranges for the child thread to run `ThreadStartFunc`, which initializes LSan thread state before invoking user code.

## Dependencies
The file depends on the interception library, sanitizer allocator/report/flags/platform support, POSIX wrappers, and LSan-specific allocator/common/thread modules. Many behaviors are guarded by `SANITIZER_INTERCEPT_*` and platform macros.

## Integration points
This is the main boundary between the process and the LSan runtime for standalone builds. The common leak engine relies on the thread registry and allocator state populated by these interceptors, and Darwin additionally layers `lsan_mac.cpp`/`lsan_malloc_mac.cpp` on top of it.

## Risks
The file has a large amount of platform-conditional behavior, so gaps in a single macro configuration can leave an API unintercepted. The destructor-iteration logic for `thread_finalize`, argument/retval handoff, and the dlsym bootstrap path are all subtle concurrency-sensitive code. It also explicitly rejects static linking through `DoesNotSupportStaticLinking()`.

## Test/build signals
Build behavior is controlled by interceptor feature macros such as `SANITIZER_POSIX`, `SANITIZER_INTERCEPT_MEMALIGN`, `SANITIZER_INTERCEPT_TIMEDJOIN`, and `SANITIZER_INTERCEPT___CXA_ATEXIT`. The final `InitializeInterceptors()` list is the clearest signal for runtime API coverage and is the first place to check when a new libc hook appears missing.
