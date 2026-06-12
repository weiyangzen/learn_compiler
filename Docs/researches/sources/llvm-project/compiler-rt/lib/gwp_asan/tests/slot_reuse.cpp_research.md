# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/slot_reuse.cpp

## Purpose
This file tests guarded slot reuse policy, including reuse after deallocation and avoiding premature reuse before every slot has been used once.

## Important APIs/Data Structures
It uses `CustomGuardedPoolAllocator`, `GPA.allocate`, `GPA.deallocate`, `GPA.pointerIsMine`, `GPA.getSize`, and a `std::set` to track observed slot pointers.

## Control Flow
Small helper allocation/deallocation loops stress reuse with 1, 2, and 127 slots. The no-reuse test allocates through the pool and checks that slots are not reused until all slots have been seen, matching allocator left-to-right first-use policy.

## Dependencies
It depends on the shared test harness and `<set>`.

## Integration Points
This validates `reserveSlot()` and `freeSlot()` behavior in the allocator core, which affects use-after-free detection quality and pool availability.

## Risks
Slot reuse too early reduces UAF detection. Random reuse after the first full pass can make tests sensitive if deterministic first-use behavior changes.

## Test/Build Signals
Passing tests indicate deallocated slots re-enter the pool and first-use allocation avoids premature slot reuse.
