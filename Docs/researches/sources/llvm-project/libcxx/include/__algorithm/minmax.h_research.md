# Research: sources/llvm-project/libcxx/include/__algorithm/minmax.h

## Purpose

`minmax.h` implements `std::minmax` for two values and initializer lists.

## Important APIs/Data Structures

`minmax(a,b,comp)` returns a pair of references; initializer-list overloads use `__minmax_element_impl` and return copied values. Visible declarations/signals in this header include `_Tp`, `_Compare`, `minmax`, `__comp`, `__minmax_element_impl`.

## Control Flow

The two-value path performs one comparison and orders the pair; the list path scans for both extrema.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/minmax_element.h` and support headers `__config`, `__functional/identity.h`, `__type_traits/is_callable.h`, `__utility/pair.h`, `initializer_list`.

## Integration Points

It integrates with `minmax_element` so list overloads use the pairwise comparison optimization.

## Risks

Lifetime of returned references matters for the two-value overload; initializer-list input must be non-empty.

## Test/Build Signals

Tests should cover ordering, ties, custom comparators, initializer lists, and reference/value return behavior.
