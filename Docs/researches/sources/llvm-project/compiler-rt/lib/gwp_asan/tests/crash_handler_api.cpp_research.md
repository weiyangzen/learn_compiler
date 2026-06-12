# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/crash_handler_api.cpp

## Purpose
This file unit-tests the crash-handler C API against synthetic allocator state and metadata without requiring real faults.

## Important APIs/Data Structures
Defines `CrashHandlerAPITest` with synthetic `AllocatorState`, `AllocationMetadata[4]`, `metadata`, `setupState`, `setupBacktraces`, `checkBacktrace`, and `checkMetadata`. Exercises `__gwp_asan_error_is_mine`, `__gwp_asan_diagnose_error`, `__gwp_asan_get_internal_crash_address`, metadata accessors, and trace accessors.

## Control Flow
Setup defines a fake pool with four slots. Tests cover pointer-not-owned, owned-but-never-allocated, double-free, invalid-free with and without metadata, use-after-free, buffer overflow, and buffer underflow. Synthetic traces are packed and verified after retrieval.

## Dependencies
Depends on `crash_handler.h`, `guarded_pool_allocator.h`, `stack_trace_compressor.h`, and `tests/harness.h`.

## Integration Points
This directly validates the API used by POSIX signal reporting and out-of-process crash handlers.

## Risks
Synthetic addresses assume page and slot layout matching `AllocatorState` helpers. If slot math changes, these tests must be updated with the implementation.

## Test/Build Signals
Passing tests indicate crash diagnosis and metadata accessor semantics are stable independently of signal delivery.
