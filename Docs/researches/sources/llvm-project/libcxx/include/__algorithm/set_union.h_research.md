# Research: sources/llvm-project/libcxx/include/__algorithm/set_union.h

## Purpose
Implements `std::set_union`, merging two sorted input ranges while preserving one representative run from the first range plus excess duplicates from either side according to standard multiplicity rules.

## Important APIs/Data Structures
Defines internal `__set_union` and public comparator/default wrappers. Key structures are two input ranges, output iterator, comparator, and internal result state for ranges integration.

## Control Flow
The algorithm compares current elements. It copies the lower element and advances that range; on equivalence it copies the first range element and advances both. Once one input ends, it copies the remainder of the other input.

## Dependencies
Depends on comparator helpers, copy, iterator operations, iterator traits, and move.

## Integration Points
Used by the classic ordered set algorithm surface and shares implementation conventions with set difference/intersection/symmetric difference.

## Risks
Multiplicity on equivalent duplicate runs must match the standard. Comparator and sorted-input assumptions are strict, and tail-copy result propagation is important for callers.

## Test/Build Signals
Tests should cover duplicates on both sides, empty ranges, disjoint ranges, equal ranges, custom comparators, and final output iterator position.
