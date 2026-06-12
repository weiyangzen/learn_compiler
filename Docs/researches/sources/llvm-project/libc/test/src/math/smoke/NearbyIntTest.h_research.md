# Research: sources/llvm-project/libc/test/src/math/smoke/NearbyIntTest.h

## Purpose
This header tests nearbyint-family functions, especially their dependence on the current rounding mode while preserving NaNs, infinities, zeros, and integers.

## Important APIs/Data Structures
NearbyIntTestTemplate<T> derives from testing::Test, defines NearbyIntFunc as T (*)(T), and uses DECLARE_SPECIAL_CONSTANTS plus FPBits for constructing one and a large exact integer boundary.

## Control Flow
The fixture has separate helper methods for NaN, infinities, zeros, integers, and subnormal behavior under nearest, toward-zero, upward, and downward rounding. The LIST_NEARBYINT_TESTS macro maps each helper to a TEST_F case.

## Dependencies
Dependencies include fenv macros, FEnvImpl, FPBits, FPMatcher, and UnitTest. It undefines LIBC_MATH_USE_SYSTEM_FENV to force the libc fenv implementation path.

## Integration Points
Typed nearbyint tests include this header and pass the libc function pointer through the macro.

## Risks
Rounding-mode control is the main risk, especially on targets with partial fenv support. nearbyint also differs from rint in exception behavior, so tests intentionally focus on values rather than FE_INEXACT.

## Test/Build Signals
Signals are all-rounding preservation of special values and integers, subnormals rounded to signed zero under nearest/toward-zero, and one-step results under directed rounding.
