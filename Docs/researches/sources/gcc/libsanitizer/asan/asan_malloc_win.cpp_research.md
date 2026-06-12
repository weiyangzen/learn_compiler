# Research: sources/gcc/libsanitizer/asan/asan_malloc_win.cpp

## Purpose
Implements Windows-specific allocation interception for both CRT allocation APIs and Win32/NT heap APIs. The file lets ASan replace `malloc`-family calls, optionally hook lower-level heap functions, and bridge allocations that originated before or outside ASan ownership.

## Important APIs/data structures
- CRT entry points: `malloc`, `calloc`, `realloc`, `_recalloc`, `free`, `_msize`, plus `_base`/`_dbg` variants.
- Exported thunk targets: `__asan_msize`, `__asan_free`, `__asan_malloc`, `__asan_calloc`, `__asan_realloc`, `__asan_recalloc`.
- Heap interceptors: `HeapAlloc`, `HeapFree`, `HeapReAlloc`, `HeapSize`, `RtlAllocateHeap`, `RtlFreeHeap`, `RtlReAllocateHeap`, `RtlSizeHeap`.
- `SharedReAlloc(...)`: central policy function for ownership-sensitive heap reallocation.
- `ReplaceSystemMalloc()`: binds CRT and heap symbols to ASan implementations.

## Control flow
CRT replacements are straightforward: collect stack traces and delegate to ASan allocator primitives. Heap API interception is more complex because pointers may be owned either by the ASan allocator, the original RTL heap, or neither. `HeapSize`/`RtlSizeHeap` query ASan only for ASan-owned blocks, otherwise they call the real heap. `HeapFree`/`RtlFreeHeap` similarly dispatch based on ownership. `SharedReAlloc` handles the mixed-ownership cases: it can pass through to the real allocator, convert an RTL allocation into an ASan allocation, convert an ASan allocation back to RTL when unsupported flags require it, or route to `asan_realloc` when the block is already under ASan control. `ReplaceSystemMalloc` then overrides CRT function symbols and optionally installs heap hooks or import-table interception for UCRT.

## Dependencies
- ASan allocator, interceptors, internal state, stack capture, and interception framework.
- `sanitizer_allocator_interface.h` for `__sanitizer_get_ownership`.
- Windows heap APIs, without including `windows.h` directly.

## Integration points
- Main Windows allocator interposition layer used by the ASan runtime.
- Exported `__asan_*` allocation functions are consumed by `asan_malloc_win_thunk.cpp`.
- Uses runtime flag `windows_hook_rtl_allocators` to decide how aggressive heap hooking should be.

## Risks
- Correct ownership detection is critical; a wrong decision can free or resize memory through the wrong heap.
- Comments note undocumented `Rtl*Heap` functions and UCRT inlining/import-table patching, both of which are fragile against Windows CRT changes.
- Some Win32 heap flags are unsupported; behavior falls back to the real heap or asserts depending on configuration.

## Test/build signals
- Separate code paths for `windows_hook_rtl_allocators` true/false imply both configurations need coverage.
- Exposed `_dbg` and CRT shim functions are a signal that debug-CRT compatibility is part of the intended build matrix.
