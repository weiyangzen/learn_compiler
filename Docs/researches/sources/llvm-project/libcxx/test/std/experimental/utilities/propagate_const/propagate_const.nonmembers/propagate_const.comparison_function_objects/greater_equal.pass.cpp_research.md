# Research: sources/llvm-project/libcxx/test/std/experimental/utilities/propagate_const/propagate_const.nonmembers/propagate_const.comparison_function_objects/greater_equal.pass.cpp

## Purpose
This test covers `std::greater_equal` function-object interoperability for `propagate_const` operands in `<experimental/propagate_const>`. Its specific target is `greater equal` under the `propagate_const.comparison_function_objects` test directory.

## Important APIs/data structures
Important names include `std::experimental::propagate_const`, helper fixture types from `propagate_const_helpers.h`, pointer-like wrapper aliases, and the operation documented by the source comments. `<propagate_const>` `template <class T> struct greater_equal<experimental::fundamentals_v2::propagate_const<T>>;`

## Control flow
The test forms wrapped operands and compares them through the standard function object, checking that comparisons delegate to the underlying pointer-like values and match the expected boolean ordering.

## Dependencies
The test depends on `<experimental/propagate_const>`, `<cassert>`, `<functional>`, `"test_macros.h"`, `"propagate_const_helpers.h"`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
It plugs into libc++ experimental utilities tests and validates that `propagate_const` composes with standard type traits, observer syntax, comparison machinery, hash support, and pointer-like test fixtures.

## Risks
Regressions can expose mutable access through const wrappers, enable deleted copy assignment/constructors, choose the wrong explicitness for converting overloads, or compare/hash wrapper objects instead of their underlying pointer-like values.

## Test/build signals
Build success plus assertions/traits are the primary signal. Representative checks include `c(p1_1,p2_1)`; `c(p2_1,p1_1)`; `!c(p1_1,p3_2)`; `c(p3_2,p1_1)`.
