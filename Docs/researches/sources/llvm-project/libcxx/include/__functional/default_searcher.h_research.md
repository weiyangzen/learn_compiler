# Research: sources/llvm-project/libcxx/include/__functional/default_searcher.h

## Purpose
This C++17 header implements `std::default_searcher`, the simple searcher object that delegates to libc++'s generic search algorithm.

## Important APIs/Data Structures
`default_searcher<ForwardIterator, BinaryPredicate>` stores pattern begin/end iterators and a binary predicate. It supports class template argument deduction.

## Control Flow
Construction captures the pattern range and predicate. Invocation creates identity projections and calls `std::__search_impl` with the corpus range, pattern range, predicate, and both identity projections.

## Dependencies
It depends on `__algorithm/search.h`, `identity`, `operations`, iterator traits, and `pair`.

## Integration Points
The searcher integrates with standard search overloads that accept searcher objects and reuses the same backend as regular `std::search`.

## Risks
Because it stores iterators by value, pattern lifetime remains the caller's responsibility. Correctness depends on `__search_impl` semantics and predicate compatibility between pattern and corpus values.

## Test/Build Signals
Tests should cover found and not-found searches, empty patterns, custom predicates, CTAD, iterator categories satisfying forward iterator requirements, and C++17 availability.
