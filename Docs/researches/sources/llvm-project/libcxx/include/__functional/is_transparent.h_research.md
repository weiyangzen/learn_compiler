# Research: sources/llvm-project/libcxx/include/__functional/is_transparent.h

## Purpose
This header provides internal traits for detecting transparent comparators and for marking stronger transparent-comparability relationships.

## Important APIs/Data Structures
`__is_transparent_v<Comparator>` is true when `Comparator::is_transparent` exists in C++14-or-newer modes. `__is_transparently_comparable_v<Comparator, KeyT, Arg>` defaults to false and is intended for explicit semantic specializations.

## Control Flow
There is no runtime control flow. The traits are compile-time variable templates selected through `void_t`.

## Dependencies
It depends on `__config` and `__type_traits/void_t.h`.

## Integration Points
Associative and unordered containers can use these traits to enable heterogeneous lookup. Comparator headers specialize related generic-transparent traits for standard comparators.

## Risks
`is_transparent` is a syntactic marker and does not guarantee semantic equivalence; the separate transparent-comparability trait exists to avoid over-enabling unsafe heterogeneous comparisons.

## Test/Build Signals
Compile tests should cover comparators with and without `is_transparent`, standard-mode availability, and container heterogeneous lookup constraints that depend on transparent comparator detection.
