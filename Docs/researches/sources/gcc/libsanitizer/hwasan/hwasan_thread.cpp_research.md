# Research: sources/gcc/libsanitizer/hwasan/hwasan_thread.cpp

## Purpose
Implements HWASan per-thread runtime state: stack/TLS tagging cleanup, allocator caches, random tag generation, fiber stack switching support, and the LSan-facing thread queries layered on top of HWASan's thread registry.

## Important APIs/data structures
Key methods on `Thread` are `Init`, `InitStackRingBuffer`, `InitStackAndTls`, `Destroy`, `StartSwitchFiber`, `FinishSwitchFiber`, `GenerateRandomTag`, and stack/TLS range accessors. Internal fields track current and next stack bounds, TLS range, DTLS pointer, allocator cache, heap and stack history ring buffers, OS thread ID, unique ID, and tagging state. The file also defines LSan bridge functions under `namespace __lsan` and the public fiber hooks `__sanitizer_start_switch_fiber` and `__sanitizer_finish_switch_fiber`.

## Control flow
Thread initialization allocates per-thread history buffers, optionally initializes the stack ring buffer immediately, discovers stack/TLS ranges, acquires DTLS state, starts the allocator cache, and clears shadow for the thread's stack and TLS. Random tag generation uses either seeded xorshift randomness or deterministic per-thread sequences. Destruction tears down allocator state, clears stack/TLS tags, frees heap history, destroys DTLS, and unregisters the current thread pointer. Fiber switching is a two-step protocol guarded by `stack_switching_`: start records the next bounds, finish publishes them and optionally returns the old bounds.

## Dependencies
Uses `hwasan.h`, mapping/poisoning helpers, the thread list, allocator internals, TLS helpers, sanitizer atomics, and DTLS support. `flags()` influences random-tag policy, verbose logging, and heap-history allocation. The LSan bridge depends on `ThreadArgRetval` and the thread list lock discipline.

## Integration points
`GetCurrentThreadLongPtr()` storage is used as the thread-local anchor for the current `Thread` and its stack ring buffer. `hwasanThreadList()` owns the lifetime of `Thread` objects. Public sanitizer fiber APIs map directly to `Thread::StartSwitchFiber` and `FinishSwitchFiber`. LeakSanitizer queries stack/TLS/DTLS state through the exported `__lsan` helpers here.

## Risks
There is subtle concurrency around stack switching, range observation, and late allocator use after thread teardown. Several LSan hooks are stubs or TODOs, which means leak-analysis integration is intentionally incomplete. The current-thread pointer must remain valid through late libc frees, so destruction sequencing is delicate.

## Test/build signals
Behavior is strongly controlled by runtime flags such as `random_tags`, `heap_history_size`, and `verbose_threads`. The file exposes public C interfaces for fiber switching, so successful linkage against sanitizer-common fiber APIs is important. TODOs in `GetRunningThreadsLocked` and `PrintThreads` are explicit signals of partial feature coverage.
