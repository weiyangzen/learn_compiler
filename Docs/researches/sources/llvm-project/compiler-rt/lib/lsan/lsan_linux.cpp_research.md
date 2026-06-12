# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_linux.cpp

## Purpose
Contains small Linux-specific standalone LSan runtime definitions for current-thread storage, thread-local allocator cache, and system malloc replacement.

## Important APIs/Data Structures
Important APIs and data include `THREADLOCAL ThreadContextLsanBase *current_thread`, `SetCurrentThread`, `GetCurrentThread`, `THREADLOCAL AllocatorCache allocator_cache`, `GetAllocatorCache`, and `ReplaceSystemMalloc`.

## Control Flow
The control flow is simple: thread start and finish code call `SetCurrentThread`, allocator paths retrieve the current thread-local cache through `GetAllocatorCache`, and `ReplaceSystemMalloc` is a no-op because ELF symbol interposition handles malloc replacement.

## Dependencies
Depends on `lsan.h`, `lsan_allocator.h`, and sanitizer platform selection through build inclusion. It assumes compiler-supported thread-local storage.

## Integration Points
Integrates with `lsan_thread.cpp` for current-thread updates, allocator code for per-thread cache access, and interceptor startup for the `ReplaceSystemMalloc` hook.

## Risks
Risks are mostly TLS-model and lifecycle related: allocator cache access before thread registration, stale current-thread pointers after finish, and platform assumptions if reused outside Linux-like standalone builds.

## Test/Build Signals
Build signals are Linux source selection in the LSan runtime build. Tests should allocate on main and worker threads, verify cache commit on thread finish, and ensure malloc replacement is still provided by interceptors rather than this no-op.

