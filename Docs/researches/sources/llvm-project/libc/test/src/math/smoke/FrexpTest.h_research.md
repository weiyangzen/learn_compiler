# Research: sources/llvm-project/libc/test/src/math/smoke/FrexpTest.h

## Purpose
This header defines reusable smoke tests for `frexp` variants, verifying significand/exponent decomposition for special values, powers of two, and representative integers.

## Important APIs/Data Structures
- `FrexpTest<T>` derives from `FEnvSafeTest`.
- `FrexpFunc` is `T (*)(T, int *)`.
- `DECLARE_SPECIAL_CONSTANTS(T)` supplies NaN, infinities, and zeros.
- `LIST_FREXP_TESTS` generates special, powers-of-two, and integer tests.
- `LIBC_FREXP_INF_NAN_EXPONENT`, when defined, sets the expected exponent for NaN and infinity.

## Control Flow
`testSpecialNumbers` checks NaN, infinities, signed zeros, and exponent outputs. `testPowersOfTwo` verifies powers from 1 through 32 decompose to `+/-0.5` with the expected exponent. `testSomeIntegers` checks non-power integer decompositions such as 24, 40, and 800 with signs mirrored.

## Dependencies
The file includes `FEnvSafeTest`, `FPMatcher`, and `Test`; constants and type metadata come from the test framework macros.

## Integration Points
Concrete `frexp*` smoke tests include this helper for each supported floating-point type. It validates both return value and out-parameter behavior.

## Risks
The header has no include guard in the shown file, so multiple inclusion could be unsafe. The test does not cover subnormals, maximum finite values, or arbitrary fractional inputs. Exponent expectations for NaN/Inf depend on the optional macro.

## Test/Build Signals
Passing generated tests signal correct special-value passthrough, zero exponent handling, signed result preservation, and basic significand/exponent decomposition.
