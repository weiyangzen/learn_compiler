# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/robust_against_nonbool.compile.pass.cpp

## Purpose
Compile-only coverage proving `flat_map` accepts comparators and predicates whose return type is boolean-testable but not exactly `bool`.

## Important APIs/Data Structures
Uses `StrictComparable`, `StrictBinaryPredicate`, and `BooleanTestable` from `boolean_testable.h`. Exercises construction, CTAD, insertions, element access, iteration, lookup, equality, erase, and `std::erase_if` with non-bool predicate results.

## Control Flow
The `test()` function builds several maps through range, sorted-unique container, and iterator constructors, then calls a broad set of APIs. Successful compilation is the assertion; there are no runtime checks.

## Dependencies
Depends on `<flat_map>`, `<vector>`, `<ranges>`, and the boolean-testable helper header.

## Integration Points
Integrates flat_map with the standard's predicate requirements, where comparator results need only be contextually convertible/testable as bool.

## Risks
The implementation risk is over-constraining algorithms or comparison wrappers to `bool` exactly, which would reject valid strict weak ordering predicates.

## Test/Build Signals
`REQUIRES: std-at-least-c++23`; compile-only pass file with no `main` requirement beyond compiling `test()`.
