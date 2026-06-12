# Research: sources/gcc/libsanitizer/lsan/lsan_thread.cpp

## Purpose
This file implements the common standalone LSan thread-registry layer. It allocates the global `ThreadRegistry`, manages `ThreadArgRetval`, and provides base thread lifecycle hooks that connect thread start/finish with allocator and TLS state.

## Important APIs/data structures
- Global `thread_registry` and `thread_arg_retval` singletons are placement-new’d during `InitializeThreads()`.
- `ThreadContextLsanBase` implements `OnStarted`, `OnFinished`, and static `ThreadStart`.
- `ThreadCreate`, `ThreadFinish`, `LockThreads`, `UnlockThreads`, `GetRunningThreadsLocked`, and `GetAdditionalThreadContextPtrsLocked` form the common registry API.
- `CreateThreadContext` allocates the concrete OS-specific `ThreadContext` with a `LowLevelAllocator`.

## Control flow
`InitializeThreads()` constructs the registry and argument/retval helper once. `ThreadContextLsanBase::OnStarted()` associates the current thread and starts allocator thread state; `OnFinished()` tears allocator state down, destroys DTLS, and clears the current-thread pointer. `ThreadCreate` and `ThreadStart` pass through to the registry, while `ThreadFinish()` finalizes the current thread ID.

## Dependencies
It depends on `lsan.h`, `lsan_allocator.h`, `lsan_common.h`, sanitizer-common placement-new, thread history, thread registry, and TLS-get-addr support.

## Integration points
Interceptors and platform startup code call `ThreadCreate`, `ThreadStart`, and `ThreadFinish`. The common leak scanner uses `LockThreads`, `GetRunningThreadsLocked`, `PrintThreads`, and `GetAdditionalThreadContextPtrsLocked` while enumerating roots.

## Risks
The extra-stack-range functions are stubbed out here, so platforms needing fake-stack support must supply it elsewhere or accept weaker reachability scanning. `EnsureMainThreadIDIsCorrect()` assumes a valid current-thread context exists when called from the main thread, which makes initialization order important.

## Test/build signals
This file is common infrastructure with no platform guard, but it only works when a concrete `ThreadContext` is provided by an OS-specific header. The presence of `PrintThreadHistory` and registry callbacks is a strong signal that thread-lifecycle tests should inspect both creation/join behavior and diagnostic output.
