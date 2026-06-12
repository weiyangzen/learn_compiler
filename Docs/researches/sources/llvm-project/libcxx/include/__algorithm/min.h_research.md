# Research: sources/llvm-project/libcxx/include/__algorithm/min.h

## Purpose

`min.h` implements `std::min` for two values and initializer lists.

## Important APIs/Data Structures

`min(a,b,comp)` returns `b` when `comp(b,a)` is true; initializer-list overloads delegate to `__min_element`/`min_element`. Visible declarations/signals in this header include `_Tp`, `_Compare`, `min`, `__comp`, `min_element`.

## Control Flow

The two-value overload performs one comparison; list overloads scan for the minimum and return a copied value.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/min_element.h` and support headers `__config`, `initializer_list`, `__undef_macros`.

## Integration Points

It shares the min-element implementation for list inputs and exposes lifetime-bound references for pairwise calls.

## Risks

Initializer lists must be non-empty; tie behavior returns the first equivalent minimum.

## Test/Build Signals

Tests should cover ties, custom comparators, initializer lists, lifetime diagnostics, and constexpr behavior.
