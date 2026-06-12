# Research: sources/gcc/libsanitizer/hwasan/hwasan_fuchsia.cpp

## Purpose
This file contains the Fuchsia-specific HWASan runtime implementation: early startup, shadow-bounds initialization, thread lifecycle hooks, tag writes via Fuchsia shadow helpers, and the platform stubs that replace Linux interceptor/signal/TSD behavior.

## Important APIs/Data Structures
Important pieces are TLS symbol `__hwasan_tls`, `EarlySanitizerInit`, `InitShadow`, `MemIsApp`, `InitThreads`, `GetCurrentThreadLongPtr`, `TagMemoryAligned`, `InitializeOsSupport`, and the thread hook helpers (`BeforeThreadCreateHook`, `ThreadCreateHook`, `ThreadStartHook`, `ThreadExitHook`). The local `Thread::InitState` carries stack bounds into new threads.

## Control Flow
Fuchsia startup enters through `EarlySanitizerInit()`, which forces `__hwasan_init()` before libc extensions run. `InitShadow()` reads shadow bounds from the platform, `InitThreads()` allocates aligned storage for thread objects plus stack ring buffers, and thread lifecycle is split into pre-create, post-create, start, and exit hooks. Memory tagging is performed by `__sanitizer_fill_shadow`, and most Linux-specific features are replaced with no-op stubs because Fuchsia does not use interceptors, POSIX TSD teardown, or signal-based mismatch handling.

## Dependencies
It depends on `sanitizer_fuchsia.h`, Zircon feature/syscall headers, thread-list and thread runtime support, reporting, and the internal HWASan interface header.

## Integration Points
The file connects the generic runtime in `hwasan.cpp` with Fuchsia’s startup and threading model. External platform hooks such as `__sanitizer_before_thread_create_hook`, `__sanitizer_thread_start_hook`, and `__sanitizer_module_loaded` feed directly into HWASan state transitions here.

## Risks
Because many Linux mechanisms are stubbed out, Fuchsia correctness depends on platform hooks arriving in the right order. Early initialization is especially sensitive: instrumented libc-extension code must not run before `__hwasan_init()`, which is why `EarlySanitizerInit()` exists.

## Test/Build Signals
Signals include `SANITIZER_FUCHSIA` gating, the explicit check for `ZX_ARM64_FEATURE_ADDRESS_TAGGING_TBI`, and exported sanitizer thread/module hook functions. Successful startup on instrumented Fuchsia binaries is the key runtime signal.
