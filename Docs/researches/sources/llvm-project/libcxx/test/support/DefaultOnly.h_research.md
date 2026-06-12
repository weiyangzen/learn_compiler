# Research: sources/llvm-project/libcxx/test/support/DefaultOnly.h

## Purpose
Defines a type that is default constructible only, for tests requiring a non-copyable/non-assignable object with lifetime counting.

## Important APIs/Data Structures
`DefaultOnly` stores `int data_`, has a public default constructor/destructor, private undeclared copy constructor and assignment operator, static `count`, and friend equality/less-than operators.

## Control Flow
Default construction sets `data_` to `-1` and increments `count`. Destruction sets `data_` to `0` and decrements `count`. Comparisons inspect `data_`.

## Dependencies
Depends on `<cassert>`.

## Integration Points
Used as a test fixture for containers and utilities that must support default construction without copy operations.

## Risks
The static `count` is shared globally and is not thread-safe. Copy suppression uses private declarations rather than deleted functions for older language compatibility.

## Test/Build Signals
Header-only support file. Dependent tests signal correctness through construction/destruction count and compile-time inability to copy.
