# Research: sources/llvm-project/libc/test/src/math/smoke/acos_test.cpp

## Purpose
Smoke-tests the double-precision `LIBC_NAMESPACE::acos` entry point for special inputs and optional denormal-mode behavior.

## Important APIs/Data Structures
Uses `LlvmLibcAcosTest = testing::FPTest<double>` and calls `LIBC_NAMESPACE::acos` directly in `TEST_F` cases.

## Control Flow
`SpecialNumbers` checks sNaN invalid, qNaN propagation, zero/negative-zero returning pi/2, infinities and out-of-domain values returning NaN with `EDOM`, and endpoint values `1` and `-1`. Optional FTZ/DAZ tests verify minimum-denormal behavior under MXCSR changes.

## Dependencies
Includes errno and fenv macros, `src/math/acos.h`, `FPMatcher`, and `Test`.

## Integration Points
This is the type-specific smoke test wired into the LLVM libc math test build for the double `acos` implementation.

## Risks
Domain errors must coordinate NaN result, `FE_INVALID`, and `errno`; denormal-mode tests are only compiled when `LIBC_TEST_FTZ_DAZ` is enabled.

## Test/Build Signals
Passing tests show correct double special-case handling and stable behavior when FTZ/DAZ treats denormals as zero.
