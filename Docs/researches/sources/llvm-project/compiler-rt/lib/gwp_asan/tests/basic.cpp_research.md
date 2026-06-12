# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/basic.cpp

## Purpose
This file tests basic `GuardedPoolAllocator` allocation, ownership, sizing, validation, and slot exhaustion behavior.

## Important APIs/Data Structures
Uses `DefaultGuardedPoolAllocator` and `CustomGuardedPoolAllocator` fixtures, `GPA.allocate`, `GPA.deallocate`, `GPA.pointerIsMine`, `GPA.getSize`, and `AllocatorState::maximumAllocationSize`.

## Control Flow
Tests initialize allocators with default or custom slot counts, allocate/deallocate valid sizes, assert invalid size/alignment requests return null, treat zero size/alignment as normalized valid inputs, and allocate all slots to ensure the next allocation fails.

## Dependencies
Depends on `tests/harness.h` and POSIX `sysconf` through `<unistd.h>`.

## Integration Points
Provides baseline confidence for the allocator API used by supporting allocators and by the rest of the test suite.

## Risks
The `TooBigForSinglePageSlots` test encodes the current one-page maximum allocation design and must change for multipage slots.

## Test/Build Signals
Passing tests indicate core allocation lifecycle and input validation work before more specialized crash or concurrency tests run.
