# Research: sources/llvm-project/libc/test/src/math/smoke/AddTest.h

## Purpose
This header defines reusable smoke tests for LLVM libc floating-point addition variants, including same-type and widening/narrowing-style APIs parameterized by output and input type.

## Important APIs/Data Structures
- `template <typename OutType, typename InType> class AddTest` derives from `FEnvSafeTest`.
- `AddFunc` is `OutType (*)(InType, InType)`.
- `DECLARE_SPECIAL_CONSTANTS` supplies constants for both output and input types.
- `LIST_ADD_TESTS` and `LIST_ADD_SAME_TYPE_TESTS` expand the reusable checks into concrete `TEST_F` cases.

## Control Flow
The helper methods cover NaNs and infinities, invalid `inf + -inf`, range errors under each rounding mode, inexact results, mixed normal/subnormal behavior for same-type operations, mixed signs, and signed-zero results. Range-error checks are skipped on Windows and skipped for same FP type because no narrowing overflow/underflow conversion is expected there.

## Dependencies
It depends on errno and fenv macros, OS properties, `FEnvSafeTest`, `FPMatcher`, and the unit-test framework. Rounding-mode checks use `LIBC_NAMESPACE::fputil::testing::ForceRoundingMode`.

## Integration Points
Concrete smoke test `.cpp` files include this header and invoke its macros for functions such as `fadd`, `f16add`, `bf16add`, and same-type generic add implementations. The header centralizes IEEE behavior expectations for addition-like APIs.

## Risks
Because tests are macro-generated, name collisions and fixture-name reuse are possible if included incorrectly. Range-error expectations differ by rounding mode and type conversion, so changes to exception or errno policy can break many downstream tests. Windows-specific exclusion means one platform has reduced coverage.

## Test/Build Signals
Passing generated tests signal correct NaN propagation, invalid-operation exceptions, overflow/underflow signaling, signed-zero rules, basic arithmetic signs, and inexact exception behavior for each addition entry point that uses this helper.
