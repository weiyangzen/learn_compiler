# Research: sources/llvm-project/libcxx/include/__debug_utils/strict_weak_ordering_check.h

## Purpose
This debug utility validates that a comparator used by sorting-like algorithms behaves as a strict weak ordering on the sorted output.

## Important APIs/Data Structures
It provides `std::__check_strict_weak_ordering_sorted(_RandomAccessIterator, _RandomAccessIterator, _Comp&)`. It uses iterator difference types, `__comp_ref_type`, `std::is_sorted`, and libc++ semantic requirement assertions.

## Control Flow
In debug hardening mode and outside constant evaluation, it first asserts the output range is sorted. It then limits validation to the first 100 elements, partitions equivalent groups, checks equivalence symmetry within each group, and checks ordering/asymmetry between groups. Non-debug builds discard parameters.

## Dependencies
It depends on `<__algorithm/comp_ref_type.h>`, `<__algorithm/is_sorted.h>`, `<__assert>`, iterator traits, and constant-evaluation detection.

## Integration Points
Sorting algorithms can invoke this after completion to diagnose invalid comparators with clear assertions rather than silently producing undefined behavior symptoms.

## Risks
The check assumes random access and can call comparators many extra times in debug mode. Stateful comparators with side effects may be perturbed.

## Test/Build Signals
Tests should cover valid comparators, non-transitive comparators, equivalence violations, debug hardening only, and no evaluation in constant-evaluated contexts.
