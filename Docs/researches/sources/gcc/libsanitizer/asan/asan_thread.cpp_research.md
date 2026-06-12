# Research: sources/gcc/libsanitizer/asan/asan_thread.cpp

## Purpose
`asan_thread.cpp` implements ASan thread lifecycle management, thread registry integration, stack/TLS bookkeeping, fake stack management for use-after-return detection, thread-local storage plumbing, and leak-sanitizer thread queries.

## Important APIs/data structures
- `AsanThreadContext` methods: `OnCreated(void *)`, `OnFinished()`.
- Global thread infrastructure:
  - `ThreadRegistry *asan_thread_registry`
  - `ThreadArgRetval *thread_data`
  - `GetAsanThreadContext(u32 tid)`
  - `InitThreads()`
  - `asanThreadRegistry()`
  - `asanThreadArgRetval()`
  - `GetThreadContextByTidLocked(u32)`
- `AsanThread` lifecycle:
  - `Create(...)`
  - `Init(...)`
  - `ThreadStart(ThreadID)`
  - `Destroy()`
  - `TSDDtor(void *)`
- Stack/fiber helpers:
  - `StartSwitchFiber(...)`
  - `FinishSwitchFiber(...)`
  - `GetStackBounds()`
  - `ClearShadowForThreadStackAndTLS()`
  - `GetStackFrameAccessByAddr(...)`
  - `GetStackVariableShadowStart(uptr)`
  - `AddrIsInStack(uptr)`
- Fake stack helpers:
  - `AsyncSignalSafeLazyInitFakeStack()`
  - `DeleteFakeStack(int tid)`
- TSD and thread lookup:
  - `GetCurrentThread()`, `SetCurrentThread(AsanThread *)`, `GetCurrentTidOrInvalid()`, `FindThreadByStackAddress(uptr)`, `EnsureMainThreadIDIsCorrect()`
- LSan bridge functions in namespace `__lsan`: `LockThreads`, `UnlockThreads`, `GetThreadRangesLocked`, and related helpers.

## Control flow
Thread infrastructure is lazily initialized by `InitThreads()`, which constructs a `ThreadRegistry` and `ThreadArgRetval` in static storage. New ASan threads are allocated with `MmapOrDie`, optionally copy arbitrary start data into the trailing flexible array, and register themselves in the thread registry along with their parent TID and creation stack.

When a thread starts, `Init()` records stack and TLS bounds, unpoisons the thread’s stack/TLS shadow, optionally initializes a fake stack for stack-use-after-return detection, and logs bounds. Non-Fuchsia platforms then call `ThreadStart()`, which marks the thread running in the registry and optionally installs an alternate signal stack.

Thread teardown runs through `Destroy()`. If the registry reports the thread was still running, the method commits thread-local malloc storage, removes alternate signal stack state, flushes per-thread stats into the dead-thread accumulator, clears stack/TLS shadow, destroys the fake stack, unmaps the `AsanThread` object, and tears down dynamic TLS state. TSD destructors route through `TSDDtor()`.

Fiber switching is handled by staging next-stack bounds and temporarily detaching the fake stack during the switch. Stack inspection helpers walk shadow memory backward from an address to recover left-redzone markers and frame metadata, enabling diagnostics about stack variable accesses.

## Dependencies
- Core ASan subsystems: allocator, interceptors, mapping, poisoning, stack traces, fake stack, stats.
- `sanitizer_common`: placement new, stack depot, thread history, TLS helpers, thread registry, thread arg/retval store.
- LeakSanitizer integration via `lsan/lsan_common.h`.
- Platform stack/TLS discovery through `GetThreadStackAndTls()` and DTLS helpers.

## Integration points
- Thread creation interceptors on POSIX/Windows construct and start `AsanThread` objects through this file.
- Stack trace capture in `asan_stack.cpp` consults per-thread unwind and stack-bound metadata defined here.
- LeakSanitizer locks the ASan thread registry and queries stack/TLS ranges through the `__lsan` bridge functions at the bottom of the file.
- Stack diagnostics, use-after-return handling, and no-return cleanup depend on fake stack and stack-bound logic here.

## Risks
- Thread objects are never reused in the registry because lingering TSD destructors make reuse unsafe; this avoids correctness bugs but increases long-lived metadata growth.
- Fake stack initialization uses a three-state pointer protocol (`0`, `1`, real pointer) and relaxed atomics, which is efficient but easy to break if the state machine changes.
- Fiber switching updates active stack bounds asynchronously; any code reading those bounds without the established protocol could misclassify addresses.
- Android has a special fallback in `GetCurrentThread()` that infers the main thread by stack address when libc clears TSD after ASan init; this is intentionally platform-fragile.

## Test/build signals
- Successful thread creation/destruction, fiber switching, and use-after-return diagnostics are strong runtime signals for this file.
- The Fuchsia and non-Fuchsia split indicates platform-specific test expectations.
- LSan compatibility depends on the `__lsan` bridge remaining accurate, so leak tests across live and dead threads indirectly validate this file.
