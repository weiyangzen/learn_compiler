# Research: sources/llvm-project/compiler-rt/lib/asan/asan_malloc_win_thunk.cpp

## Purpose
This static-runtime thunk file provides ASan-aware CRT allocation symbols for Windows projects linked with the static C runtime.

## Important APIs/Data Structures
Under `SANITIZER_STATIC_RUNTIME_THUNK`, it imports `__asan_msize`, `__asan_free`, `__asan_malloc`, `__asan_calloc`, `__asan_realloc`, and `__asan_recalloc`, then defines CRT allocation and debug helper symbols as noinline forwarding wrappers or no-op compatibility functions.

## Control Flow
Allocation functions forward directly to imported ASan DLL exports while disabling tailcall optimization to preserve stack frames. `_expand` returns null. Debug CRT functions mostly return neutral values, report ownership via `__sanitizer_get_ownership`, or expose simple globals such as `_crtDbgFlag`.

## Dependencies
It depends on sanitizer allocator interface and imported exports from the dynamic ASan runtime. The file uses Windows-specific declarations and is compiled only for static runtime thunk builds.

## Integration Points
Static CRT-linked user code resolves malloc-family symbols to this object, while actual allocation is handled by the ASan runtime DLL. It complements `asan_malloc_win.cpp`, which exports the imported functions.

## Risks
Debug CRT compatibility is intentionally shallow. Some upstream report functions are commented out due to conflicts with `ucrtbased`. Signature mismatches with CRT variants can cause link issues.

## Test/Build Signals
Windows `/MT` and `/MTd` ASan builds should link and route allocations through ASan. Tests should cover debug CRT symbol availability and ownership checks.
