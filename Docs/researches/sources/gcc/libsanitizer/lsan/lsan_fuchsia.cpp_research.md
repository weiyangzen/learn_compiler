# Research: sources/gcc/libsanitizer/lsan/lsan_fuchsia.cpp

## Purpose
This file provides the standalone Fuchsia LeakSanitizer runtime entry points around thread creation and startup. It adapts Fuchsia’s sanitizer hooks to LSan’s thread registry and supplies the Fuchsia-specific `ThreadContext` behavior.

## Important APIs/data structures
- `ThreadContext::OnCreated` stores stack bounds gathered before a thread starts.
- `ThreadContext::OnStarted` records allocator-cache bounds after the thread is running.
- `InitializeMainThread()` registers the initial thread from `GetThreadStackTopAndBottom`.
- The exported `__sanitizer_before_thread_create_hook`, `__sanitizer_thread_create_hook`, `__sanitizer_thread_start_hook`, and `__sanitizer_thread_exit_hook` are the system integration surface.

## Control flow
Before thread creation, the runtime ensures LSan is initialized, refreshes the main-thread OS ID, captures the new thread’s stack bounds, and allocates a registry entry. On successful thread start, `ThreadStart` fills cache bounds and calls into `ThreadContextLsanBase::ThreadStart`; on failed creation it explicitly finalizes the unused registry entry, and on thread exit it calls `ThreadFinish()`.

## Dependencies
The file depends on `zircon/sanitizer.h`, `lsan.h`, `lsan_allocator.h`, and the thread abstractions from `lsan_thread.h`. It reuses common helpers such as `GetAllocatorCacheRange`, `GetTid`, and `GetCurrentThreadId`.

## Integration points
This is the standalone thread model for Fuchsia and pairs directly with `lsan_common_fuchsia.cpp`. The `UseExitcodeOnLeak()` definition here is consumed by the exit hook in the common Fuchsia file.

## Risks
Correct registration depends on the platform hook ordering promised by Fuchsia. The code assumes the pre-thread hook receives valid `stack_base` and `stack_size`, and that allocator-cache bounds are stable during startup. If creation failures are not reported correctly, the registry can retain dead thread entries.

## Test/build signals
The file is compiled only for `SANITIZER_FUCHSIA`. It intentionally does not install POSIX-style atexit or atfork handlers, so Fuchsia coverage needs hook-based startup/teardown tests instead of POSIX interceptor tests.
