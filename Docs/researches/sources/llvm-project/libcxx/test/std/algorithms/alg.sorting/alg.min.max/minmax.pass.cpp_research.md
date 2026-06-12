# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/minmax.pass.cpp

## Purpose
Tests `std::minmax(a, b)` default comparison, returned reference pair, and tie behavior.

## Important APIs/Data Structures
Uses `std::minmax`, `std::pair<const T&, const T&>`, integers, and address identity assertions.

## Control Flow
Equal and unequal integer pairs are tested in both argument orders. Equal values should produce `{first argument, second argument}` by reference, while unequal values return numeric min and max.

## Dependencies
Uses `<algorithm>`, `<utility>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Validates classic min/max pair semantics and constexpr reference-pair behavior.

## Risks
Only two-element scalar cases are covered; initializer-list and iterator variants are separate files.

## Test/Build Signals
Runtime assertions always run; C++14+ static constexpr checks use static local integers because addresses must be constant.
