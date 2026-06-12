# Research: sources/gcc/libsanitizer/hwasan/hwasan_allocation_functions.cpp

## Purpose
This file implements the exported `__sanitizer_*` allocator API surface and aliases it to libc allocation names when interceptor mode or Fuchsia support is enabled. It is the bridge between external callers and the internal HWASan allocator.

## Important APIs/Data Structures
The local `DlsymAlloc` helper derives from `DlSymAllocator` and handles bootstrap allocations before full runtime initialization. Important exported functions are `__sanitizer_malloc`, `__sanitizer_calloc`, `__sanitizer_realloc`, `__sanitizer_free`, `__sanitizer_posix_memalign`, `__sanitizer_mallinfo`, `__sanitizer_malloc_usable_size`, and the alias macros that expose `malloc`, `free`, `calloc`, `realloc`, and friends.

## Control Flow
Most functions collect a stack trace via `GET_MALLOC_STACK_TRACE` and forward into `hwasan_malloc`-family routines. Early allocations use `DlsymAlloc::Use()` or `PointerIsMine()` to avoid recursion before `hwasan_inited` is stable. On leak-sanitizer-enabled builds, bootstrap allocations are registered and unregistered as root regions. At the bottom of the file, alias macros expose the `__sanitizer_*` implementations as real libc symbol wrappers.

## Dependencies
It depends on `hwasan.h`, `interception/interception.h`, `sanitizer_allocator_dlsym.h`, allocator interface headers, and indirectly on LSan root-region hooks.

## Integration Points
This file is where external allocation entry points reach the internal allocator in `hwasan_allocator.cpp`. It also ties into the interceptor/linker model by declaring weak aliases for libc functions and by preserving Fuchsia’s different symbol-export style.

## Risks
Bootstrap allocation is the main hazard. If `DlsymAlloc` usage or init-state checks are wrong, early `malloc` traffic can recurse into an uninitialized runtime. Mallinfo-style functions are mostly stubs, so callers expecting rich allocator statistics will not get them.

## Test/Build Signals
Signals include `ENSURE_HWASAN_INITED()` inside `__sanitizer_malloc`, the alias blocks guarded by `HWASAN_WITH_INTERCEPTORS || SANITIZER_FUCHSIA`, and the explicit stubbed implementations for `mallopt` and `malloc_stats`. Presence of the wrapper symbols is a link-time validation signal.
