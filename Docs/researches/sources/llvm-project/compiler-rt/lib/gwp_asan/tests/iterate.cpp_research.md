# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/iterate.cpp

## Purpose
This file tests `GuardedPoolAllocator::iterate()` over live allocations in a requested address range.

## Important APIs/Data Structures
It uses `CustomGuardedPoolAllocator`, `GPA.allocate`, `GPA.deallocate`, `GPA.disable`, `GPA.enable`, `GPA.iterate`, and the allocator iterate callback type.

## Control Flow
Tests allocate multiple objects, disable the allocator as required by the iterate contract, collect callback results over ranges, and verify only live allocations within `[Base, Base + Size)` are reported. Deallocated allocations should not be reported.

## Dependencies
It depends on the shared test harness and standard containers/assertions used by the tests.

## Integration Points
`iterate()` is exported for Android/libmemunreachable-style heap scanning. These tests protect the callback contract and disabled-allocator precondition.

## Risks
The callback must not allocate, and callers must hold the disabled state. Range boundary mistakes can omit allocations or report out-of-range metadata.

## Test/Build Signals
Passing tests indicate live allocation iteration respects range and deallocation state.
