# Research: sources/llvm-project/libcxx/test/std/experimental/utilities/propagate_const/propagate_const.nonmembers/swap.pass.cpp

## Purpose
This test covers member and non-member swap behavior for `propagate_const` in `<experimental/propagate_const>`. Its specific target is `swap` under the `propagate_const.nonmembers` test directory.

## Important APIs/data structures
Important names include `std::experimental::propagate_const`, helper fixture types from `propagate_const_helpers.h`, pointer-like wrapper aliases, and the operation documented by the source comments. `<propagate_const>` `template <class T> constexpr void swap(propagate_const<T>& x, propagate_const<T>& y);`

## Control flow
The test creates wrapped values, swaps them through the member or ADL/non-member API, and verifies that ownership or pointer identity is exchanged without breaking const-propagating behavior.

## Dependencies
The test depends on `<experimental/propagate_const>`, `"test_macros.h"`, `"propagate_const_helpers.h"`, `<cassert>`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
It plugs into libc++ experimental utilities tests and validates that `propagate_const` composes with standard type traits, observer syntax, comparison machinery, hash support, and pointer-like test fixtures.

## Risks
Regressions can expose mutable access through const wrappers, enable deleted copy assignment/constructors, choose the wrong explicitness for converting overloads, or compare/hash wrapper objects instead of their underlying pointer-like values.

## Test/build signals
Build success plus assertions/traits are the primary signal. Representative checks include `swap_called`.
