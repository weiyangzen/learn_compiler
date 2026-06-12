# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_libignore.h

## Purpose
`sanitizer_libignore.h` declares the `LibIgnore` helper used to suppress sanitizer interceptor work for selected dynamic libraries or non-instrumented modules.

## Important APIs/Data Structures
`LibIgnore` exposes `AddIgnoredLibrary`, `IgnoreNoninstrumentedModules`, `OnLibraryLoaded`, `OnLibraryUnloaded`, `IsIgnored`, and `IsPcInstrumented`. Internal structures include `Lib`, `LibCodeRange`, fixed arrays for ignored ranges and instrumented ranges, a mutex-protected library list, and atomic range counters.

## Control Flow
Inline `IsIgnored` scans loaded ignored ranges first and reports whether the PC is in an explicitly ignored library. If non-instrumented tracking is enabled, it returns true for PCs not found in instrumented ranges. `IsPcInstrumented` scans the instrumented range array.

## Dependencies
The header includes `sanitizer_internal_defs.h`, `sanitizer_common.h`, `sanitizer_atomic.h`, and `sanitizer_mutex.h`. It depends on sanitizer atomics for lock-free read-side checks and mutexes for load/update paths.

## Integration Points
The implementation file updates ranges from module maps. Interceptors use the inline query path because it is hot. Suppression parsing code can register library templates before runtime loader events are processed.

## Risks
The fixed maximums are 128 ignored ranges, 1024 instrumented ranges, and 1024 library templates. Inline scans are linear in the current range count. Range unload uses an atomic `end = 0`, so readers must tolerate transient stale begin values.

## Test/Build Signals
Unit tests should exercise read-side queries, unloaded ranges, capacity checks, non-instrumented tracking, and concurrent load/query memory ordering.
