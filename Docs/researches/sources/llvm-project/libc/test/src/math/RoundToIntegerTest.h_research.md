# Research: sources/llvm-project/libc/test/src/math/RoundToIntegerTest.h

## Purpose
Provides shared tests for lround, llround, lrint, llrint, and related float-to-integer conversions.

## Important APIs/Data Structures
RoundToIntegerTestTemplate<FloatType, IntType, TestModes>, RoundToIntegerFunc, ROUNDING_MODES, test_one_input, MPFR round_to_long helpers, and LIST_ROUND_TO_INTEGER_TESTS macros.

## Control Flow
The fixture disables FP traps when needed, tests infinity/NaN implementation-defined errors, ordinary numbers, fractions, integer overflow, subnormal ranges, and normal ranges; TestModes variants repeat under all fenv rounding modes.

## Dependencies
Depends on errno, FPUtil FEnvImpl/FPBits, architecture macros, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, fenv/math macros, and libc_errno.

## Integration Points
Used by lround/llround/lrint/llrint variants, including f16 and bf16 targets in math/CMakeLists.txt.

## Risks
MPFR comparisons are skipped when IntType is wider than long, leaving reduced coverage for long long on some hosts. Error behavior is partly implementation-defined and guarded by CMake options not always forwarded.

## Test/Build Signals
Signals are InfinityAndNaN, RoundNumbers, Fractions, IntegerOverflow, SubnormalRange, and NormalRange passing, with errno/FE_INVALID asserted for expected errors.
