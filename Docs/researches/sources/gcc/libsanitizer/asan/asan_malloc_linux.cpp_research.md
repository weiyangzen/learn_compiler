# Research: sources/gcc/libsanitizer/asan/asan_malloc_linux.cpp

## Purpose
Defines Unix-family replacement `malloc`/`free`/`realloc`-style entry points for ASan and, on Android, optionally installs a libc malloc-dispatch table so system allocation calls route into the ASan allocator.

## Important APIs/data structures
- Direct interceptors: `malloc`, `calloc`, `realloc`, `free`, `cfree`, `posix_memalign`, `memalign`, `aligned_alloc`, `valloc`, `pvalloc`, `malloc_usable_size`, `mallinfo`, `mallopt`, `malloc_stats`.
- `struct DlsymAlloc : DlSymAllocator<DlsymAlloc>`: bootstrap allocator used before ASan runtime initialization is safe.
- Android dispatch tables `MallocDebugK` and `MallocDebugL`.
- `ReplaceSystemMalloc()` implementation for Android and a no-op variant elsewhere.

## Control flow
Each intercepted allocation function first decides whether to route through the special `DlsymAlloc` bootstrap path. That path is used before `TryAsanInitFromRtl()` succeeds or for pointers owned by the dlsym allocator, preventing recursion while the runtime resolves libc symbols. Once ASan is ready, normal calls capture allocation/free stack traces and delegate to `asan_malloc`, `asan_calloc`, `asan_realloc`, `asan_free`, or alignment helpers. On Android, `ReplaceSystemMalloc` looks up `__libc_malloc_dispatch` and installs the ASan dispatch table variant matching the libc layout.

## Dependencies
- `asan_allocator.h`, `asan_interceptors.h`, `asan_internal.h`, `asan_stack.h`.
- LeakSanitizer root-region APIs to suppress bootstrap allocator leaks.
- `sanitizer_allocator_dlsym.h` and allocator-check helpers from sanitizer-common.

## Integration points
- Provides the allocator-facing half of libc interception used by the runtime after startup.
- Cooperates with `asan_new_delete.cpp` and platform malloc wrappers by funneling work into the common ASan allocator.
- Android dispatch replacement integrates with bionic internals instead of pure symbol interposition.

## Risks
- Bootstrap allocation is sensitive: if symbol resolution or init order changes, recursion or leaked bookkeeping can occur.
- Android dispatch structs are private libc ABI; comments explicitly note format drift across releases.
- `mallinfo`/`mallopt` are stubbed to prevent libc interaction, so callers expecting meaningful data get neutral results.

## Test/build signals
- Platform guards cover Linux, FreeBSD, NetBSD, Solaris, Haiku, and Fuchsia; a successful build across those targets validates symbol availability.
- Runtime behavior on Android depends on finding `__libc_malloc_dispatch`, making integration tests on real bionic variants especially valuable.
