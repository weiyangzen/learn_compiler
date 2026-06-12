# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.union/set_union_move.pass.cpp

## Purpose
This focused test verifies that `std::set_union` works with move iterators and move-only elements, producing a single representative for equal elements.

## Important APIs/Data Structures
- `std::set_union` invoked with `std::make_move_iterator`.
- `std::vector<MoveOnly>` for both input ranges and the result.
- `std::back_inserter` as output iterator.

## Control Flow
`main` creates two one-element vectors containing equal `MoveOnly(2)` values. It calls `set_union` over move iterators into a result vector, then asserts the result has exactly one element with value `2`.

## Dependencies
Includes `<algorithm>`, `<iterator>`, `<vector>`, `<cassert>`, libc++ `test_macros.h`, and `MoveOnly.h`. It is unsupported in C++03.

## Integration Points
The file guards classic set-union support for move-only values when source ranges are accessed through move iterators.

## Risks
This is a narrow regression test and does not cover larger move-only ranges or custom comparators. It relies on `MoveOnly` supporting ordering/equality needed by the algorithm.

## Test/Build Signals
The two assertions on result size and stored value are the runtime pass criteria.
