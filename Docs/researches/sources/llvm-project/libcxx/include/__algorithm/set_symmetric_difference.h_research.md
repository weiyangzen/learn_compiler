# Research: sources/llvm-project/libcxx/include/__algorithm/set_symmetric_difference.h

## Purpose
Implements `std::set_symmetric_difference`, writing sorted elements that appear in exactly one of two sorted input ranges, accounting for duplicate cancellation.

## Important APIs/Data Structures
Provides internal `__set_symmetric_difference` and public comparator/default overloads. Important data structures are two input iterator pairs, an output iterator, comparator reference, and the internal result object carrying final iterators.

## Control Flow
The loop compares current elements from both ranges. If one side is less, that value is copied and that side advances. Equivalent elements cancel one occurrence from each side. When either range ends, the remainder of the other range is copied to output.

## Dependencies
Depends on comparator helpers, copy, iterator operations, iterator traits, and move.

## Integration Points
Complements the other ordered set algorithms and is used by `<algorithm>` plus ranges adapters that consume the internal result. It assumes the same strict sorted input contract.

## Risks
Duplicate cancellation semantics are easy to get wrong, especially when runs have different lengths. Tail-copy return values and output advancement must remain exact.

## Test/Build Signals
Tests should cover unequal duplicate counts, empty inputs, all-equal inputs, disjoint ranges, custom comparators, and output iterator return behavior.
