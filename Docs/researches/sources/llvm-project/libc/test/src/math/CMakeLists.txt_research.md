# Research: sources/llvm-project/libc/test/src/math/CMakeLists.txt

## Purpose
Defines the LLVM libc math unit-test suite and registers a large set of floating-point tests, including the helper-header consumers listed in this work item.

## Important APIs/Data Structures
Uses add_custom_target(libc-math-unittests), many add_fp_unittest calls, NEED_MPFR markers, HDRS for shared fixtures such as AddTest.h and RoundToIntegerTest.h, DEPENDS target lists, FLAGS, UNIT_TEST_ONLY, and add_subdirectory for generic, smoke, exhaustive, and performance_testing.

## Control Flow
CMake declares the suite, then sequentially registers math test executables with source files, helper headers, and implementation/support dependencies. At the end it adds generic and smoke subdirectories, and adds exhaustive/performance_testing only when not LLVM_LIBC_FULL_BUILD.

## Dependencies
Dependencies span libc math functions, FPUtil helpers, errno/fenv/math macros, MPFR-enabled test helpers, stdlib rand/srand for sampled arithmetic tests, bfloat16 support for bf16 variants, and algorithm/array support utilities.

## Integration Points
This file is the central build integration point for the math helper headers in this subset: AddTest, CeilTest, DivTest, FAbsTest, FmaTest, MulTest, NearbyIntTest, RIntTest, RoundToIntegerTest, and others are attached to concrete test sources here.

## Risks
The file is large and mechanically repetitive, so dependency drift or missing HDRS entries can affect modular builds. Some tests are marked NEED_MPFR or UNIT_TEST_ONLY, so coverage varies by build configuration and target platform.

## Test/Build Signals
Build signals are successful creation of libc-math-unittests and all enabled add_fp_unittest targets; runtime signals depend on each generated executable passing its MPFR or special-case comparisons.
