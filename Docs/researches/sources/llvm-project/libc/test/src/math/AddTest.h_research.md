# Research: sources/llvm-project/libc/test/src/math/AddTest.h

## Purpose
Defines reusable MPFR-based tests for floating add-like functions with configurable input and output types.

## Important APIs/Data Structures
AddTest<OutType, InType>, AddFunc, FPBits-derived normal/subnormal bounds, LIST_ADD_TESTS, and LIST_ADD_SAME_TYPE_TESTS.

## Control Flow
Iterates sampled subnormal and normal input ranges, builds complementary x/y values, and compares func(x,y) against MPFR Operation::Add under all rounding modes with 0.5 tolerance.

## Dependencies
Depends on CPP algorithm max, FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Included by math test sources registered in math/CMakeLists.txt for fadd, daddl, f16add, bf16add, and same-type add coverage.

## Risks
Sampling is broad but not exhaustive; step computation and storage-width behavior are critical for small formats.

## Test/Build Signals
Passing SubnormalRange and NormalRange tests across all rounding modes is the key signal.
