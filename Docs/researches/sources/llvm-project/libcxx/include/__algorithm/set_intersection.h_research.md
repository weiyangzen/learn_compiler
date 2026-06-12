# Research: sources/llvm-project/libcxx/include/__algorithm/set_intersection.h

## Purpose
Implements `std::set_intersection`, writing the sorted elements present in both input ranges with multiplicity equal to the minimum count in each range.

## Important APIs/Data Structures
Defines scalar `__set_intersection`, optimized helpers for one-sided random-access skipping, and public comparator/default overloads. Important structures include result triples, iterator categories, comparator refs, and possibly unwrap/advance operations for optimized paths.

## Control Flow
The core loop compares current elements. It advances the lower side, copies and advances both sides on equivalence, and stops when either input is exhausted. Random-access-aware paths can skip ahead using binary search style operations when category and size make that profitable.

## Dependencies
Depends on comparison helpers, copy-like output assignment, iterator operations, iterator traits, and move utilities.

## Integration Points
Part of the ordered set algorithm family and shares comparator semantics with difference, union, and symmetric difference. Internal result forms support ranges wrappers that need final input positions.

## Risks
Duplicate multiplicity and advancement order are the main correctness risks. Any skip optimization must preserve comparator equivalence and avoid invalid iterator arithmetic for non-random-access inputs.

## Test/Build Signals
Tests should include duplicate-heavy inputs, disjoint ranges, one empty range, custom comparator ordering, mixed iterator categories, and result iterator positions.
