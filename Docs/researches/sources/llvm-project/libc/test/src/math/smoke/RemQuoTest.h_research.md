# Research: sources/llvm-project/libc/test/src/math/smoke/RemQuoTest.h

## Purpose
Provides shared smoke tests for `remquo` variants.

## Important APIs/Data Structures
`RemQuoTestTemplate<T>` derives from `FEnvSafeTest`, uses `FPBits<T>` and `Sign`, and accepts a function pointer shaped like `T (*)(T, T, int *)`.

## Control Flow
The test suite checks special numerator/denominator combinations and equal numerator/denominator cases while validating both remainder and quotient-output bits.

## Dependencies
Uses `FPBits`, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `remquo*` smoke tests include the header and pass their libc function to the template.

## Risks
Correctness depends on both the floating remainder and side-effect quotient output; invalid inputs must not produce misleading quotient state.

## Test/Build Signals
Runtime failures identify remainder sign errors, invalid special-case handling, or quotient-bit contract regressions.
