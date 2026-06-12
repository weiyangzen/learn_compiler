# Research: sources/gcc/libsanitizer/lsan/lsan_linux.cpp

## Purpose
This file provides the minimal Linux/NetBSD/Fuchsia thread-local storage hooks needed by standalone LSan. It keeps the current `ThreadContextLsanBase` pointer and a thread-local `AllocatorCache` for non-Darwin platforms.

## Important APIs/data structures
- TLS `current_thread` with `GetCurrentThread()` and `SetCurrentThread()`.
- TLS `allocator_cache` with `GetAllocatorCache()`.
- `ReplaceSystemMalloc()` stub.

## Control flow
There is no complex control flow: thread start paths store the current context pointer, allocator calls retrieve the cache, and `ReplaceSystemMalloc()` intentionally does nothing.

## Dependencies
The file includes `lsan_allocator.h` and `lsan_thread.h` behind the platform guard.

## Integration points
`lsan_thread.cpp`, `lsan_posix.cpp`, and allocator code rely on these hooks to associate allocations and thread events with the current thread. This file is the non-Darwin counterpart to the TLS/current-thread machinery in `lsan_common_mac.cpp`.

## Risks
The implementation is intentionally small, which means any platform that needs extra thread-local state must add it elsewhere. The empty `ReplaceSystemMalloc()` also documents that this layer is not responsible for libc malloc replacement on these targets.

## Test/build signals
Compiled only for `SANITIZER_LINUX || SANITIZER_NETBSD || SANITIZER_FUCHSIA`. There are no direct tests implied in the file, but failures here typically surface as missing thread association or allocator-cache misuse in broader LSan tests.
