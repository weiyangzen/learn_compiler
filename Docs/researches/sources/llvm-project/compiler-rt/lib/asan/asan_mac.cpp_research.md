# Research: sources/llvm-project/compiler-rt/lib/asan/asan_mac.cpp

## Purpose
This Apple-only file implements ASan platform hooks, Mach-O global discovery, shadow flushing, and libdispatch worker-thread tracking.

## Important APIs/Data Structures
It provides `FindDynamicShadowStart`, `AsanApplyToGlobals`, `FlushUnneededASanShadowMemory`, `asan_register_worker_thread`, `asan_block_context_t`, `alloc_asan_context`, dispatch interceptors, and block wrappers for dispatch APIs.

## Control Flow
Mach-O global registration locates the image containing a needle with `dladdr`, reads the `__DATA,__asan_globals` section, and applies the requested registration operation. Dispatch wrappers capture the parent ASan thread id, wrap function or block callbacks, register worker threads on execution, then call the original callback and free context when appropriate.

## Dependencies
It depends on Mach-O/dyld APIs, libdispatch declarations, pthreads, ASan interceptors/internal/mapping/stack/thread, sanitizer atomic/libc/mac helpers, and allocator functions.

## Integration Points
Core global registration calls `AsanApplyToGlobals` for Mach-O images. Common interceptor initialization picks up dispatch interceptors on Apple. Worker registration integrates GCD callbacks into ASan thread reporting.

## Risks
Dispatch block wrapping depends on block support and callback lifetime. Some platform hooks are no-ops because Apple ASan does not support static linkage. Mach-O section names must match compiler emission.

## Test/Build Signals
Apple tests should cover global registration in dylibs, dispatch async/apply/thread reports, dynamic shadow mapping, and builds with and without blocks support.
