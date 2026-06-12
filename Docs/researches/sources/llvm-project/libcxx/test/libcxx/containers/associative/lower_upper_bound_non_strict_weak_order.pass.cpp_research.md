# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/lower_upper_bound_non_strict_weak_order.pass.cpp

## Purpose
Preserves legacy lower/upper bound behavior for ordered associative containers with comparators that are not strict weak orderings when `_LIBCPP_ENABLE_LEGACY_TREE_LOWER_UPPER_BOUND` is defined.

## Important APIs/Data Structures
Defines `Interval`, `ExclusiveLess`, and `right_open`. Exercises `std::set<Interval, ExclusiveLess>` and `std::map<Interval, int, ExclusiveLess>` lower and upper bound operations.

## Control Flow
Each container is populated with disjoint intervals. The test calls mutable and const `upper_bound` for an overlapping interval and expects the later interval; it calls `lower_bound` and expects the earlier interval.

## Dependencies
Includes `<cassert>`, `<map>`, `<set>`, and `<utility>`. Adds the legacy macro through compile flags and excludes C++03 through C++14.

## Integration Points
Covers an intentional compatibility escape hatch in tree bound lookup, modeled after interval-map-like comparators.

## Risks
The tested comparator is invalid by standard requirements, so this protects temporary compatibility rather than recommended behavior. Removing the escape hatch should retire or change this test.

## Test/Build Signals
Runtime assertions on returned iterators and interval endpoints provide the signal.
