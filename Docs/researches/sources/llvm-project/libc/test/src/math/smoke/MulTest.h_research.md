# Research: sources/llvm-project/libc/test/src/math/smoke/MulTest.h

## Purpose
This header tests generic floating multiplication helpers across same-type or narrowing combinations, with emphasis on special values, invalid operations, range errors, and inexact signaling.

## Important APIs/Data Structures
MulTest<OutType, InType> uses separate output and input special constants, InFPBits payload construction, MulFunc as OutType (*)(InType, InType), ForceRoundingMode, errno matchers, and FP exception matchers.

## Control Flow
The fixture checks NaN propagation, sNaN invalid exceptions, infinity sign rules, signed-zero products, exact simple products, invalid inf*zero cases, overflow/underflow behavior under four rounding modes, and one explicit inexact result.

## Dependencies
Dependencies are errno and fenv macros, BasicOperations, FEnvSafeTest, FPMatcher, UnitTest, and fputil::testing rounding utilities.

## Integration Points
LIST_MUL_TESTS instantiates the same checks for the implementation under test, often fputil generic arithmetic or libc arithmetic entry points.

## Risks
Rounding-mode behavior and errno expectations are target-sensitive. Narrowing conversions intensify risks around when overflow/underflow flags are raised and whether ERANGE is set.

## Test/Build Signals
Signals include FE_INVALID for sNaN and inf*zero, FE_OVERFLOW/FE_UNDERFLOW plus FE_INEXACT and ERANGE for range errors, and exact value equality for normal simple products.
