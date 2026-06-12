# Research: sources/gcc/libsanitizer/lsan/lsan_thread.h

## Purpose
This header declares the common thread abstractions used by standalone LSan. It defines the shared `ThreadContextLsanBase` fields and exposes the registry/helper APIs that platform-specific implementations build on.

## Important APIs/data structures
- `ThreadContextLsanBase` stores `stack_begin_`, `stack_end_`, `cache_begin_`, and `cache_end_` and overrides the thread-registry lifecycle hooks.
- `InitializeThreads`, `InitializeMainThread`, `ThreadCreate`, `ThreadFinish`, `GetCurrentThread`, `SetCurrentThread`, and `EnsureMainThreadIDIsCorrect` are the primary APIs.
- `GetCurrentThreadId()` is a thin helper over the current context.

## Control flow
The header itself is declarative, but it defines the common shape of thread startup: create a context, start it with OS ID and thread type, then query current-thread state through `GetCurrentThread*` helpers.

## Dependencies
It includes sanitizer-common `sanitizer_thread_arg_retval.h` and `sanitizer_thread_registry.h`.

## Integration points
OS-specific headers (`lsan_posix.h`, `lsan_fuchsia.h`) provide the concrete `ThreadContext` type promised here, and `lsan_thread.cpp` implements the declared helpers. Other runtime files depend on these declarations instead of touching sanitizer-common thread types directly.

## Risks
Because `ThreadContext` is only forward-declared here, mismatches between this contract and platform subclasses are easy to introduce. The current-thread helper API also assumes thread-local context has been initialized before use.

## Test/build signals
This is interface-only code, but it is central to build success across every standalone LSan platform. Any test exercising thread creation, join, detach, or leak checking across thread boundaries passes through this contract.
