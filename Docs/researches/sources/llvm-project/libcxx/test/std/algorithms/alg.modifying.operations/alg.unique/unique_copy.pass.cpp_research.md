# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/unique_copy.pass.cpp

## Purpose
This file validates legacy `std::unique_copy` without a custom predicate across input and output iterator categories, including a move-only input assignment scenario.

## Important APIs/Data Structures
The primary API is `std::unique_copy(first,last,result)`. `AssignableFromMoveOnly` accepts assignment from `MoveOnly` to prove the algorithm supports move-only input values in a compatible output type.

## Control Flow
The templated `test<InIter, OutIter>()` runs fixed duplicate patterns and checks output values plus returned output iterator position. `main` enumerates input and output iterator wrappers, then runs an explicit `MoveOnly` source to `AssignableFromMoveOnly` destination case.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<iterator>`, and helper headers `MoveOnly.h`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
This test covers the classic algorithm surface that the ranges `unique_copy` test later refines with concepts and result objects.

## Risks
It does not test custom predicates; that is separated into `unique_copy_pred.pass.cpp`. The move-only test uses raw arrays and a narrow output type.

## Test/Build Signals
Runtime assertions always run. `static_assert(test_constexpr())` is enabled for standard modes after C++17.
