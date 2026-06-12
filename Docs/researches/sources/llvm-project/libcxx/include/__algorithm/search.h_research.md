# Research: sources/llvm-project/libcxx/include/__algorithm/search.h

## Purpose
Implements `std::search` and internal search helpers for finding a pattern range inside another range with predicates and projections.

## Important APIs/Data Structures
Key APIs are `__search_forward_impl`, `__search_random_access_impl`, overloaded `__search_impl`, public predicate/default `search`, and the C++17 searcher overload. Data structures are `pair<Iter,Iter>` for match bounds, `_IterOps`, iterator category constraints, predicates, and projections.

## Control Flow
The public overloads wrap default equality or caller predicates and identity projections. `__search_impl` selects a random-access implementation when both ranges support it, otherwise a forward implementation. Both scan for a first matching pattern element, then compare the rest; random access additionally precomputes sizes and stops when no full pattern can remain. Empty pattern returns the start position.

## Dependencies
Depends on comparator helpers, iterator operations, identity, advance, iterator concepts and traits, callable/invoke traits, and `pair`.

## Integration Points
Used by classic `<algorithm>` and by ranges internals that need projected search behavior. The searcher overload delegates to the supplied searcher object and extracts its first iterator.

## Risks
Risks include incorrect empty-pattern semantics, sentinel advancement, projection invocation order, and random-access size arithmetic. Predicate callability diagnostics and returned end positions must match the standard.

## Test/Build Signals
Tests should cover empty pattern/text, single-element pattern, repeated partial matches, custom predicates/projections, forward-only iterators, random-access early exit, and C++17 searcher objects.
