# Research: sources/llvm-project/libcxx/include/__algorithm/max.h

## Purpose

`max.h` implements `std::max` for two values and initializer lists.

## Important APIs/Data Structures

`max(a,b,comp)` returns `b` when `comp(a,b)` is true; initializer-list overloads delegate to `__max_element`/`max_element`. Visible declarations/signals in this header include `_Tp`, `_Compare`, `max`, `__comp`, `max_element`.

## Control Flow

The two-value overload performs one comparison; list overloads find the maximum element and return a value copy.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/max_element.h` and support headers `__config`, `initializer_list`, `__undef_macros`.

## Integration Points

It builds on max-element scanning for list inputs and exposes lifetime-bound references for two-value overloads.

## Risks

Initializer-list overloads require non-empty lists by standard contract; comparator asymmetry affects tie behavior, which returns the first equivalent maximum.

## Test/Build Signals

Tests should cover ties, custom comparators, initializer lists, lifetime diagnostics, and constexpr behavior.
