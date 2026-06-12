# Research: sources/llvm-project/compiler-rt/lib/asan/asan_internal.h

## Purpose
This private header centralizes ASan runtime configuration, internal entry points, platform hooks, and shadow magic constants.

## Important APIs/Data Structures
It declares initialization helpers, platform exception/shadow/malloc/runtime checks, dynamic shadow lookup, stack unpoisoning, global image application, deadly signal handling, TLS/TSD wrappers, dlopen/atexit/fork hooks, `ASAN_ON_ERROR`, and exported state such as `replace_intrin_cached` and `death_callback`. It defines all shadow byte magic values and stack frame magic markers.

## Control Flow
The header itself has no runtime flow. It defines contracts that platform files and core runtime files implement and call during startup, error handling, and shutdown.

## Dependencies
It includes flags, internal interface declarations, sanitizer common utilities, libc helpers, and stacktrace support. It explicitly rejects building the ASan runtime with ASan instrumentation enabled.

## Integration Points
Most ASan source files include this header. Platform files implement declared hooks; report, allocator, poison, and interceptor code use magic constants for diagnostics.

## Risks
Magic values are part of report classification and shadow legend behavior. Build-time macros such as `ASAN_LOW_MEMORY` and `ASAN_DYNAMIC` influence defaults and runtime linkage behavior.

## Test/Build Signals
Builds should fail if the runtime is accidentally ASan-instrumented. Runtime tests validate shadow legends, platform hook availability, and initialization sequencing.
