# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/late_init.cpp

## Purpose
This file verifies that a zero-initialized `GuardedPoolAllocator` can safely exist before initialization and later become active.

## Important APIs/Data Structures
It uses `GuardedPoolAllocator`, `options::Options`, `shouldSample()`, `init()`, and `uninitTestOnly()`.

## Control Flow
The test calls `shouldSample()` repeatedly before initialization and expects false. It then enables options with `SampleRate = 1`, initializes the allocator, expects sampling to become true, and uninitializes test state.

## Dependencies
It depends on allocator, options, and harness headers.

## Integration Points
This protects startup behavior where malloc can be called before the supporting allocator initializes GWP-ASan.

## Risks
If default sampling state changes, early allocations may incorrectly enter an uninitialized guarded pool or trigger modulo/PRNG bugs.

## Test/Build Signals
Passing this test confirms pre-init sampling is inert and late init activates sampling.
