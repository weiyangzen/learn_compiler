# Research: sources/llvm-project/libc/test/src/math/SqrtTest.h

## Purpose
Provides the reusable fixture and macros for square-root tests over subnormal and sampled normal ranges.

## Important APIs/Data Structures
- `SqrtTest<OutType, InType>` derives from `FEnvSafeTest` and defines `SqrtFunc = OutType (*)(InType)`.
- `test_denormal_values` checks subnormal powers of two and a broad subnormal sample.
- `test_normal_range` samples storage values and filters NaNs plus negative numeric inputs.
- `LIST_SQRT_TESTS` and `LIST_NARROWING_SQRT_TESTS` emit `TEST_F` cases for same-type and narrowing variants.

## Control Flow
The fixture builds inputs from `FPBits`, invokes the supplied function pointer, and checks the result against `mpfr::Operation::Sqrt` for all rounding modes at 0.5 ulp.

## Dependencies
- Includes observed directly: `test/UnitTest/FEnvSafeTest.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `utils/MPFRWrapper/MPFRUtils.h`.
- MPFR operations referenced: `Sqrt`.

## Integration Points
This header is consumed by per-function test sources that include it and expand its `LIST_*` macros with a concrete `LIBC_NAMESPACE` math entrypoint. It provides test registration but no standalone test binary by itself.

## Risks
- Negative and NaN inputs are skipped in the sampled range, leaving exceptional-domain assertions to callers or other tests. Very small storage formats rely on the computed sampling step remaining useful.
- Because the file is template/macro based, many failures are detected only when a consuming test instantiates the fixture.

## Test/Build Signals
- Compile signal: consumers instantiate the template and generated `TEST_F` cases without signature or type errors.
- Runtime signal: generated tests compare function outputs with MPFR matchers under the rounding modes requested by the fixture.
- No standalone executable is defined by this header alone.
