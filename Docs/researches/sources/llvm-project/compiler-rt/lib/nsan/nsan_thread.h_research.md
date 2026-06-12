# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_thread.h

## Purpose
This header declares NSan thread state, stack/TLS tracking, allocator cache ownership, and thread-specific-data lifecycle hooks.

## Important APIs/Data Structures
`NsanThread` stores user callback/argument, stack switching state, current and next stack bounds, TLS range, per-thread malloc storage, pthread destructor iteration count, and starting signal set. Methods include `Create`, `Init`, `ThreadStart`, `Destroy`, stack/TLS accessors, `AddrIsInStack`, `StartSwitchFiber`, `FinishSwitchFiber`, and `malloc_storage`.

Free functions are `GetCurrentThread`, `SetCurrentThread`, `NsanTSDInit`, and `NsanTSDDtor`.

## Control Flow
The header defines the lifecycle contract: create thread metadata, initialize it from the running thread, run the user callback, and destroy metadata through TSD teardown.

## Dependencies
It depends on `nsan_allocator.h`, sanitizer common helpers, and sanitizer POSIX definitions.

## Integration Points
`nsan_interceptors.cpp` uses this type to wrap `pthread_create`. `nsan_allocator.cpp` uses `GetCurrentThread` to select allocator caches. Stack unwinding in `nsan.cpp` uses current thread stack bounds.

## Risks
Thread-local state must be initialized before allocation and unwinding rely on it. Fiber stack switching support must avoid reporting stale stack bounds. TSD destructor iteration behavior is platform-sensitive.

## Test/Build Signals
Runtime signals include successful thread creation/join under NSan, correct allocator cache behavior per thread, and valid stack traces from checks in worker threads.
