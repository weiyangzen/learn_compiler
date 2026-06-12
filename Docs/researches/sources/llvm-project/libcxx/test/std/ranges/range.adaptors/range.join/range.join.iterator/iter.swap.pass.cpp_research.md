# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.join/range.join.iterator/iter.swap.pass.cpp

## Purpose
Tests `iter_swap` customization forwarding and constraints for `join_view::iterator`.

## Important APIs/Data Structures
Uses `IterMoveSwapAwareView` and `NonSwappableView` built from `copying_iterator<int*>`.

## Control Flow
The test swaps adjacent elements in a raw buffer, asserts noexcept, verifies the aware inner iterator `iter_swap` counter increments, and checks LWG3517 by ensuring non-indirectly-swappable inner iterators make the join iterator non-swappable.

## Dependencies
Depends on `<ranges>`, `<cassert>`, and local `../types.h`.

## Integration Points
Integrates join iterator swapping with the standard customization-point protocol.

## Risks
Risks include bypassing inner `iter_swap`, wrongly declaring noexcept, or exposing swap for proxy iterators that cannot safely swap.

## Test/Build Signals
Unsupported before C++20; runtime assertions and `static_assert` constraints are the signal.
