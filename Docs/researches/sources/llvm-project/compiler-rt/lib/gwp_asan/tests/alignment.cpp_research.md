# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/alignment.cpp

## Purpose
This test file validates allocator alignment helper math for left/right placement and backing-size calculations.

## Important APIs/Data Structures
Defines `AlignmentTestGPA`, a subclass exposing protected `getRequiredBackingSize`, `alignUp`, and `alignDown`. Tests cover `LeftAlignedAllocs`, `SingleByteAllocs`, `PageSizedAllocs`, and `MoreThanPageAllocs`.

## Control Flow
Each test calls static helper wrappers with synthetic addresses, alignments, sizes, and a fixed page-size assumption of `0x1000`, then compares exact arithmetic results.

## Dependencies
Depends on `guarded_pool_allocator.h` and `tests/harness.h`.

## Integration Points
Protects helper logic used by `GuardedPoolAllocator::allocate` when deciding how much backing memory is needed and where to place the user pointer inside a slot.

## Risks
The tests assume simplified multipage slot boundaries even though current maximum allocation size is one page. They need expansion if allocator slot sizing changes.

## Test/Build Signals
Passing tests indicate alignment helpers preserve guard-page detection guarantees for sub-page, page, and over-page alignments.
