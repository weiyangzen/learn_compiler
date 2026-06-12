# Research: sources/llvm-project/libc/test/src/math/smoke/ModfTest.h

## Purpose
This header tests modf-family functions that split a value into fractional return value and integral out-parameter.

## Important APIs/Data Structures
ModfTest<T> uses ModfFunc as T (*)(T, T *), DECLARE_SPECIAL_CONSTANTS, fputil::abs, and fputil::trunc. The integral component is passed by pointer and checked after each call.

## Control Flow
Special-number tests verify signed zeros, infinities, and NaN return behavior. Integer and fractional tests assert exact split results, while the range test samples storage values and checks abs(frac)<1, trunc(x)==integral, and integral+frac==x.

## Dependencies
Dependencies are cpp::max, BasicOperations, NearestIntegerOperations, FEnvSafeTest, FPMatcher, UnitTest, and math_macros.

## Integration Points
LIST_MODF_TESTS binds the shared fixture to typed modf implementations.

## Risks
The range invariant can be sensitive to floating addition exactness and to signed-zero treatment. Like LogbTest.h, the file content does not show an include guard, so duplicate inclusion would be a structural risk.

## Test/Build Signals
Signals are correct signed fractional zeros for integer inputs, integral out-parameter preservation, finite fractional parts, and reconstruction of sampled finite inputs.
