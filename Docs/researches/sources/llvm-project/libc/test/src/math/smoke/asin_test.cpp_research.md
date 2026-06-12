# Research: sources/llvm-project/libc/test/src/math/smoke/asin_test.cpp

## Purpose
Smoke-tests the double-precision `LIBC_NAMESPACE::asin` implementation.

## Important APIs/Data Structures
Uses `LlvmLibcAsinTest = testing::FPTest<double>` and calls `LIBC_NAMESPACE::asin`.

## Control Flow
`SpecialNumbers` verifies sNaN invalid, qNaN propagation, signed zeros, infinities and out-of-domain finite values as NaN, and endpoints `1` and `-1` as +/-pi/2. Optional FTZ/DAZ tests ensure min-denormal compares as zero.

## Dependencies
Includes fenv macros, `src/math/asin.h`, `FPMatcher`, and `Test`.

## Integration Points
This file is the double smoke-test unit for LLVM libc `asin`.

## Risks
Signed zero preservation and FTZ/DAZ denormal behavior are distinct from ordinary finite-domain checks.

## Test/Build Signals
Passing tests confirm double special cases, endpoint constants, and optional denormal-mode behavior.
