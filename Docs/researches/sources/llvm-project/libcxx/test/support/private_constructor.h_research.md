# Research: sources/llvm-project/libcxx/test/support/private_constructor.h

## Purpose
Defines a comparable type that can only be constructed through a factory, useful for tests involving non-public constructors and heterogeneous comparisons.

## Important APIs/Data Structures
`PrivateConstructor` exposes `static make(int)` and `get()`. It stores an `int` in a private member and has a private constructor.

## Control Flow
The factory creates an instance by invoking the private constructor. Free `operator<` overloads compare two `PrivateConstructor` values or compare one with an `int`.

## Dependencies
The header is self-contained.

## Integration Points
Associative container and transparent comparator tests use this to ensure operations can work with values that are not directly constructible by users.

## Risks
The free comparison operators are non-inline definitions in a header, which is acceptable for many single-translation-unit tests but can be risky if linked from multiple objects.

## Test/Build Signals
Compile success verifies access boundaries are respected; downstream ordering assertions validate comparison behavior.
