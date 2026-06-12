# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.join/types.h

## Purpose
Provides shared helper views, iterators, buffers, and concept fixtures for the `range.join` test directory.

## Important APIs/Data Structures
Important APIs/data structures include `globalBuffer`, `ChildViewBase`, `ChildView`, `ParentView`, `CopyableChild`, `CopyableParentTemplate`, `InputValueIter`, `ValueView`, `BufferView`, the inner/outer aliases for input/forward/bidirectional and common/non-common matrices, `copying_iterator`, `InnerRValue`, `move_swap_aware_iter`, `IterMoveSwapAwareView`, `StashingIterator`, `StashingRange`, and `ConstNonJoinableRange`.

## Control Flow
The header layers small view adapters around raw buffers, controls const/non-const iterator differences, models prvalue inner references, and uses static assertions to confirm the intended concepts.

## Dependencies
Depends on `<concepts>`, `<cstdint>`, `<string>`, `<tuple>`, `test_macros.h`, `test_iterators.h`, and `test_range.h`.

## Integration Points
It is the common integration layer used by join view constructor, begin/end, iterator, sentinel, and regression tests.

## Risks
Risks include helper aliases no longer modeling their named concepts, which would weaken the meaning of many tests; proxy move/swap and stashing helpers are particularly sensitive.

## Test/Build Signals
No standalone main; build signals come from static assertions when included by the C++20 join tests.
