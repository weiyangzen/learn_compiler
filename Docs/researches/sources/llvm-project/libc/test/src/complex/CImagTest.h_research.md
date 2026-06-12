# Research: sources/llvm-project/libc/test/src/complex/CImagTest.h

## Purpose
Provides a reusable typed fixture for testing complex imaginary-part functions such as `cimag`, `cimagf`, `cimagl`, and wider variants.

## Important APIs/Data Structures
Defines `template <typename CFPT, typename FPT> class CImagTest`, function pointer type `CImagFunc`, `testSpecialNumbers`, `testRoundedNumbers`, and macro `LIST_CIMAG_TESTS`.

## Control Flow
The fixture calls a supplied function on complex values and compares the returned imaginary component with expected floating-point values. Special-number cases cover NaNs, infinities, normals, denormals, and signed zeros; rounded-number cases cover ordinary positive and negative imaginary parts.

## Dependencies
Includes FEnv-safe testing, FP matchers, unit-test framework, and math macros for special constants.

## Integration Points
Used by individual complex imaginary-part test sources to instantiate consistent tests for each complex floating type.

## Risks
Signed-zero expectations for imaginary components are subtle, especially with expressions like `0.0 - 0.0i`. The fixture assumes C++ complex literal support in tests.

## Test/Build Signals
As a header, signal comes from successful instantiation through `LIST_CIMAG_TESTS` and exact `EXPECT_FP_EQ` behavior in including tests.
