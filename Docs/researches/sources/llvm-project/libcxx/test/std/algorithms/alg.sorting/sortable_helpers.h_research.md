# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/sortable_helpers.h

## Purpose
This header supplies sortable test value types and a non-borrowed range wrapper for libc++ sorting algorithm tests. It distinguishes trivial versus non-trivial copyability, comparator-provided versus `operator<` ordering, traced copies, and borrowed-range behavior.

## Important APIs/data structures
Important data structures are `TrivialSortable`, `NonTrivialSortable`, `TrivialSortableWithComp`, `NonTrivialSortableWithComp`, `TracedCopy`, and `NonBorrowedRange<Iter>`. The sortable types compare by `value / 10` while their `less` functions compare full `value`, creating distinguishable ordering semantics for tests.

## Control flow
The header defines simple constructors, copy behavior, comparison operators or nested `Comparator`s, and `static_assert`s for trivial copyability. In C++20 and later it adds `TracedCopy`, which increments a `copied` counter on copy construction/assignment, and `NonBorrowedRange`, whose sentinel adapts around contiguous iterator limitations noted in a comment.

## Dependencies
Depends on `<cstddef>`, `<type_traits>`, `test_macros.h`, and, for C++20+, `<compare>`, `<iterator>`, and `test_iterators.h`. It is a header-only test helper guarded by `SORTABLE_HELPERS_H`.

## Integration points
Sorting tests include this header when they need custom value categories, comparator-only sortable types, copy tracing, or a range that should return dangling from range algorithms. It centralizes type definitions that would otherwise be duplicated across algorithm tests.

## Risks
Because the friend comparisons intentionally group values by tens, tests using these types must know whether they are validating grouped ordering or full-value ordering. `NonBorrowedRange` contains a workaround for contiguous iterator/sentinel behavior, so changes to iterator unwrapping can affect it.

## Test/build signals
Build signals are the header's `static_assert`s and successful inclusion in downstream tests. It has no standalone `main`.
