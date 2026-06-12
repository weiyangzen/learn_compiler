# Research: sources/llvm-project/libc/test/src/complex/ConjTest.h

## Purpose
Provides a reusable typed fixture for testing complex conjugate functions across floating-point complex types.

## Important APIs/Data Structures
Defines `template <typename CFPT, typename FPT> class ConjTest`, function pointer type `ConjFunc`, `testSpecialNumbers`, `testRoundedNumbers`, and macro `LIST_CONJ_TESTS`.

## Control Flow
The fixture passes complex inputs to a supplied conjugate function and compares the full complex result with `EXPECT_CFP_EQ`. Special tests cover real-part and imaginary-part NaNs, infinities, normals, denormals, and signed-zero corner cases. Rounded tests cover ordinary values in all sign combinations.

## Dependencies
Includes FEnv-safe testing, FP matchers, unit-test framework, and math macros.

## Integration Points
Used by concrete `conj*` tests to share exact complex expectations across double, float, long double, and extended types.

## Risks
Complex signed-zero representation is subtle; comments document cases where arithmetic syntax cannot directly represent a desired complex zero pair. NaN sign preservation is also important.

## Test/Build Signals
Header signal is successful macro instantiation and exact complex floating comparisons in including tests.
