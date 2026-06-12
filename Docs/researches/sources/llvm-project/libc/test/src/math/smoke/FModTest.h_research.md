# Research: sources/llvm-project/libc/test/src/math/smoke/FModTest.h

## Purpose
This header defines reusable smoke tests for `fmod` variants, with extensive special-value, errno, fenv, and extreme-regular cases.

## Important APIs/Data Structures
- `FmodTest<T>` derives from `FEnvSafeTest`.
- `FModFunc` is `T (*)(T, T)`.
- `TEST_SPECIAL` clears exceptions, calls `f`, checks the result, errno, denormal exception cleanup, and expected fenv flags.
- `DENORM_EXCEPT` abstracts platform-specific denormal exception names.
- `LIST_FMOD_TESTS` emits `SpecialNumbers` and `RegularExtreme`.

## Control Flow
`testSpecialNumbers` enumerates signed zero dividends, infinite dividends, zero divisors, infinite divisors, quiet and signaling NaNs in both operands, representative regular values, and max/min normal and denormal combinations. `testRegularExtreme` adds large-exponent modulo tiny-divisor cases for float-sized and double-sized types, gated by `sizeof(T)`.

## Dependencies
The header undefines system fenv use and includes errno/fenv macros, `FEnvImpl`, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `fmod*` smoke tests include this helper for multiple FP types. It centralizes the C math domain-error behavior for invalid modulo inputs and the exact sign rules for zero remainders.

## Risks
The helper uses macros with an expected local function pointer name `f`, making refactors easy to break. The special-case matrix is large and repetitive, so omissions or duplicated cases can be hard to notice. Platform denormal exception handling is normalized but may still hide target-specific behavior.

## Test/Build Signals
Passing generated tests signal correct `fmod` special cases, NaN/signaling-NaN behavior, `EDOM` for domain errors, invalid exceptions, signed remainder zeros, and extreme finite modulo computations.
