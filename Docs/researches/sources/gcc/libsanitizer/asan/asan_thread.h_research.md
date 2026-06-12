# Research: sources/gcc/libsanitizer/asan/asan_thread.h

## Purpose
`asan_thread.h` declares ASan’s per-thread runtime objects and thread-registry interfaces. It is the central private header for stack bounds, TLS state, fake stack ownership, per-thread stats, and thread lookup.

## Important APIs/data structures
- `class AsanThreadContext : public ThreadContextBase`
  - fields: `announced`, `destructor_iterations`, `thread`
  - overrides: `OnCreated`, `OnFinished`
- `class AsanThread`
  - lifecycle: `Create(...)`, `TSDDtor`, `Destroy`, `Init`, `ThreadStart`, `RunThread`
  - stack/TLS queries: `stack_top`, `stack_bottom`, `stack_size`, `tls_begin`, `tls_end`, `dtls`
  - identity/context: `tid`, `context`, `set_context`
  - diagnostics: `GetStackFrameAccessByAddr`, `GetStackVariableShadowStart`, `AddrIsInStack`
  - fake stack control: `DeleteFakeStack`, `StartSwitchFiber`, `FinishSwitchFiber`, `get_fake_stack`, `get_or_create_fake_stack`
  - unwind flag: `isUnwinding`, `setUnwinding`
  - storage access: `malloc_storage`, `stats`, `extra_spill_area`, `GetStartData`
  - private internals: `SetThreadStackAndTls`, `ClearShadowForThreadStackAndTLS`, `AsyncSignalSafeLazyInitFakeStack`, `GetStackBounds`
- Related free functions:
  - `asanThreadRegistry()`, `asanThreadArgRetval()`
  - `GetThreadContextByTidLocked(u32)`
  - `GetCurrentThread()`, `SetCurrentThread(AsanThread *)`, `GetCurrentTidOrInvalid()`, `FindThreadByStackAddress(uptr)`, `EnsureMainThreadIDIsCorrect()`

## Control flow
The header establishes the lifecycle contract rather than implementing it: threads are created via static factory methods, associated with a persistent `AsanThreadContext`, initialized when execution begins, and destroyed through TSD teardown or explicit exit paths. It also codifies the distinction between normal stack state and in-progress fiber switching by exposing separate fake-stack accessors that return null during switches.

## Dependencies
- `asan_allocator.h`, `asan_fake_stack.h`, `asan_internal.h`, `asan_stats.h`
- `sanitizer_common` libc, thread arg/retval, and thread registry headers
- Forward declaration of `__sanitizer::DTLS`

## Integration points
- `asan_stack.cpp`, Windows/POSIX thread interceptors, allocator code, and leak-sanitizer bridges all depend on these declarations.
- The flexible `start_data_[]` tail enables thread-creation interceptors to pack platform-specific start records directly into the `AsanThread` object.
- The `extra_spill_area_` accessor exposes storage used by instrumentation/runtime cooperation.

## Risks
- The class is designed to be valid when zero-initialized via `mmap`; introducing constructors or non-trivial initialization assumptions would break allocation semantics.
- The comment stating `AsanThreadContext` objects are never freed and must stay small is enforced by size assumptions elsewhere; growth beyond expectations could hurt scalability.
- Several APIs are safe only under registry locks or on the owning thread, but the constraints are documented informally rather than encoded in types.

## Test/build signals
- The `COMPILER_CHECK(sizeof(AsanThreadContext) <= 256)` shows a concrete size budget for thread contexts.
- Successful cross-module compilation of thread interceptors and stack utilities is a baseline signal because many files include this header.
