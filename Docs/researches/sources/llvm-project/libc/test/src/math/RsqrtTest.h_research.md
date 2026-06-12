# Research: sources/llvm-project/libc/test/src/math/RsqrtTest.h

## Purpose
Provides the reusable fixture and registration macros for testing reciprocal square-root functions over denormal and sampled normal inputs.

## Important APIs/Data Structures
- `RsqrtTest<OutType, InType>` derives from `FEnvSafeTest` and defines `RsqrtFunc = OutType (*)(InType)`.
- `test_denormal_values` validates power-of-two subnormal mantissas plus an even subnormal sample.
- `test_normal_range` samples the full storage domain and skips NaNs and negative inputs.
- `LIST_RSQRT_TESTS` and `LIST_NARROWING_RSQRT_TESTS` register the two fixture methods for same-type and narrowing entrypoints.

## Control Flow
Each generated test passes the libc function pointer into the fixture. The fixture converts integer payloads through `FPBits`, calls the function, and compares against `mpfr::Operation::Rsqrt` in all rounding modes with 0.5 ulp tolerance.

## Dependencies
- Includes observed directly: `test/UnitTest/FEnvSafeTest.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `utils/MPFRWrapper/MPFRUtils.h`.
- MPFR operations referenced: `Rsqrt`.

## Integration Points
This header is consumed by per-function test sources that include it and expand its `LIST_*` macros with a concrete `LIBC_NAMESPACE` math entrypoint. It provides test registration but no standalone test binary by itself.

## Risks
- The sampled normal loop intentionally skips invalid domains, so domain-error behavior for negative values must be covered elsewhere. The subnormal sampling uses a fixed count and depends on `HIDDEN_BIT / COUNT` staying nonzero for the target type.
- Because the file is template/macro based, many failures are detected only when a consuming test instantiates the fixture.

## Test/Build Signals
- Compile signal: consumers instantiate the template and generated `TEST_F` cases without signature or type errors.
- Runtime signal: generated tests compare function outputs with MPFR matchers under the rounding modes requested by the fixture.
- No standalone executable is defined by this header alone.
