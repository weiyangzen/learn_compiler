# Research: sources/llvm-project/libc/test/src/math/smoke/TotalOrderTest.h

## Purpose
Provides common tests for IEEE `totalorder` predicates.

## Important APIs/Data Structures
`TotalOrderTestTemplate<T>` is a `FEnvSafeTest` fixture using `Sign`, typed constants, and an `int (*)(const T *, const T *)` pointer-based predicate.

## Control Flow
It verifies less-than, greater-than, equality, single-NaN comparisons, NaN sign ordering, quiet versus signaling NaNs, and NaN payload ordering.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `totalorder*` tests include this file to validate every supported FP type.

## Risks
Total ordering is representation-sensitive and must order values that ordinary comparisons cannot, especially signed zeros and multiple NaN encodings.

## Test/Build Signals
Passing tests confirm deterministic total ordering for finite values, zeros, infinities, and NaNs.
