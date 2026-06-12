# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/cons/from_range.cc

## Purpose
Behavioral and CTAD coverage for the C++23 `from_range` constructors of `std::multimap`.

## Important APIs/Data Structures
Checks the feature-test macro, deduction from pair-like and tuple-like ranges, comparator and allocator preservation, and actual constructed element order across several range categories.

## Control Flow
After a deduction-guide section, the generic `do_test` harness builds multimaps from ranges of varying sizes, compares them against a stably sorted reference sequence, and verifies stored comparator and allocator state.

## Dependencies
System/library headers: <map>, <algorithm>, <ranges>, <span>, <testsuite_allocator.h>, <testsuite_hooks.h>, <testsuite_iterators.h>, <tuple>.

## Integration Points
This is the ranges-era companion to the older CTAD test file and provides one of the few direct behavior checks for multimap construction from arbitrary ranges.

## Risks
The reference oracle is indirect but reasonable: it assumes stable sorting by key reflects the logical multimap content expected after insertion from the source range.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
