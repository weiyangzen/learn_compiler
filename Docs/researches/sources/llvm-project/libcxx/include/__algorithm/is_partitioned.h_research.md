# Research: sources/llvm-project/libcxx/include/__algorithm/is_partitioned.h

## Purpose

`is_partitioned.h` implements `std::is_partitioned`, checking that all predicate-true elements precede all predicate-false elements.

## Important APIs/Data Structures

`is_partitioned` delegates to `std::find_if_not` to find the first false element, then `std::none_of` to ensure no later true element exists. Visible declarations/signals in this header include `_InputIterator`, `_Predicate`, `is_partitioned`, `__pred`.

## Control Flow

The algorithm performs at most two linear scans: one for the partition boundary and one for a violating true element after that boundary.

## Dependencies

Direct dependencies are support headers `__config`.

## Integration Points

It composes existing predicate algorithms rather than duplicating scan logic.

## Risks

Predicate side effects see a two-phase traversal, and non-idempotent predicates can make the result unstable.

## Test/Build Signals

Tests should cover empty/all-true/all-false ranges, a valid mixed partition, a late violating true element, and stateful predicates.
