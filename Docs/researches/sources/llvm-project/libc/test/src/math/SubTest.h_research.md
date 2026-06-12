# Research: sources/llvm-project/libc/test/src/math/SubTest.h

## Purpose
Provides a reusable subtract-operation fixture for bfloat16, float16, float, double, long double, and widening/narrowing combinations used by wrapper tests.

## Important APIs/Data Structures
- `SubTest<OutType, InType>` derives from `FEnvSafeTest` and defines `SubFunc = OutType (*)(InType, InType)`.
- Nested `InConstants` supplies `FPBits`, storage type, and min/max normal/subnormal boundaries.
- `test_subnormal_range` and `test_normal_range` sample mirrored input pairs and compare with `mpfr::Operation::Sub`.
- `LIST_SUB_TESTS` and `LIST_SUB_SAME_TYPE_TESTS` register the fixture for ordinary and suffixed type groups.

## Control Flow
The loops walk subnormal or normal storage ranges with a capped step, form `x` and mirrored `y`, package them as `mpfr::BinaryInput`, call the function pointer, and check all rounding modes at 0.5 ulp.

## Dependencies
- Includes observed directly: `src/__support/CPP/algorithm.h`, `test/UnitTest/FEnvSafeTest.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `utils/MPFRWrapper/MPFRUtils.h`.
- MPFR operations referenced: `Sub`.

## Integration Points
This header is consumed by per-function test sources that include it and expand its `LIST_*` macros with a concrete `LIBC_NAMESPACE` math entrypoint. It provides test registration but no standalone test binary by itself.

## Risks
- The sampling is broad but not exhaustive. It focuses on positive storage intervals and mirrored operands, so sign-combination and exceptional cases depend on the shared helper or companion tests.
- Because the file is template/macro based, many failures are detected only when a consuming test instantiates the fixture.

## Test/Build Signals
- Compile signal: consumers instantiate the template and generated `TEST_F` cases without signature or type errors.
- Runtime signal: generated tests compare function outputs with MPFR matchers under the rounding modes requested by the fixture.
- No standalone executable is defined by this header alone.
