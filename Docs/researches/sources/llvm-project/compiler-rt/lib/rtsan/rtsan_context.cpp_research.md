# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_context.cpp

## Purpose
Implements per-thread RTSan context storage and the depth counters that track realtime and bypass state.

## Important APIs/Data Structures
Defines `Context` methods, `GetContextForThisThread`, a `pthread_key_t context_key`, `pthread_once_t key_once`, and `InternalFreeWrapper` for pthread key destruction. Context instances are allocated with sanitizer_common `InternalAlloc` and placement-new constructed.

## Control Flow
`GetContextForThisThreadImpl` creates the pthread TLS key once, retrieves the current context pointer, allocates and constructs one if absent, and stores it with `pthread_setspecific`. `RealtimePush/Pop` and `BypassPush/Pop` increment/decrement depth counters. Query methods return whether depth is greater than zero.

## Dependencies
Depends on `rtsan_context.h`, `rtsan.h`, sanitizer_common internal allocator and placement new, and POSIX pthread TLS APIs.

## Integration Points
Public RTSan APIs in `rtsan.cpp` mutate this context for realtime enter/exit and disable/enable. `rtsan_assertions.h` reads it to decide whether a call is a violation.

## Risks
Depth counters are plain signed integers and can underflow on unmatched pop calls. Context destruction calls `InternalFree` but does not run a nontrivial destructor; this is currently acceptable because `Context` is trivial. This implementation is POSIX-specific because it uses pthread keys.

## Test/Build Signals
`rtsan_test_context.cpp` verifies default, nested realtime, and nested bypass state transitions. POSIX builds must link pthread support through the RTSan CMake files.

