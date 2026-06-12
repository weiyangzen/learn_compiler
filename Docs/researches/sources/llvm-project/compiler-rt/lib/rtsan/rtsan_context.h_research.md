# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_context.h

## Purpose
Declares RTSan's per-thread context object and RAII bypass helper.

## Important APIs/Data Structures
Defines class `Context` with realtime and bypass depth counters, push/pop/query methods, deleted copy/move operations, class `ScopedBypass`, and `GetContextForThisThread()`.

## Control Flow
Header-defined `ScopedBypass` pushes bypass state in its constructor and pops it in its destructor. Other methods are implemented in `rtsan_context.cpp`.

## Dependencies
This header is self-contained within namespace `__rtsan` and avoids sanitizer_common includes.

## Integration Points
Used by `rtsan.cpp` for public API state updates, by `rtsan_assertions.h` for violation gating, and by unit tests for direct state validation.

## Risks
The API exposes manual push/pop pairs without guards for underflow. `ScopedBypass` stores a reference, so callers must ensure the referenced context outlives the RAII object.

## Test/Build Signals
`rtsan_test_context.cpp` directly checks this API. `rtsan_test_assertions.cpp` validates that bypass state suppresses violation callbacks.

