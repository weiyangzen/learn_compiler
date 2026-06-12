# Research: sources/llvm-project/libcxx/include/__algorithm/unique.h

## Purpose
Implements `std::unique`, removing consecutive equivalent elements in place by moving retained values forward and returning the new logical end.

## Important APIs/Data Structures
Defines internal `__unique` with predicate/projection support and public predicate/default `unique` overloads. Important structures are forward iterators, predicate, projection, and `_IterOps` move behavior.

## Control Flow
The algorithm finds the first adjacent duplicate. If none exists, it returns `last`. From that point, it scans ahead and moves each non-equivalent element into the next retained position, finally returning the iterator after the retained sequence.

## Dependencies
Depends on adjacent_find or equivalent predicate scanning, comparator helpers, iterator operations, identity projection, invoke/callability traits, and move.

## Integration Points
Used by classic `<algorithm>` and likely ranges unique wrappers through the projected internal helper. It pairs with `unique_copy` for non-mutating output behavior.

## Risks
Only consecutive duplicates are removed, so predicate state and projection invocation order matter. Move assignment into overlapping positions must support proxy/move-only values. Returned iterator is central to caller cleanup.

## Test/Build Signals
Tests should cover no duplicates, all duplicates, custom predicates/projections, move-only elements, forward-only iterators, and returned logical end.
