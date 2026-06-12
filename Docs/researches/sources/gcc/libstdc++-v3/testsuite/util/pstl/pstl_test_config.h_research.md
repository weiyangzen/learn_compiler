# Research: sources/gcc/libstdc++-v3/testsuite/util/pstl/pstl_test_config.h

## Purpose
Defines compile-time feature and known-failure macros used by PSTL tests to selectively disable or adjust cases for specific compiler, architecture, and debug-mode combinations.

## Important APIs/Data Structures
- This file exports only preprocessor macros such as `_PSTL_ICC_16_17_TEST_REDUCTION_BOOL_TYPE_RELEASE_64_BROKEN` and `_PSTL_CLANG_TEST_BIG_OBJ_DEBUG_32_BROKEN`.
- Each macro expands to a boolean expression over compiler/version/platform predefined macros.

## Control Flow
- There is no runtime control flow.
- Inclusion makes a set of condition macros available for later `#if` gates in PSTL tests and helper utilities.
- The `_MSC_VER`/`_DEBUG` guard also defines `_SCL_SECURE_NO_WARNINGS` to suppress Microsoft STL debug warnings.

## Dependencies
- Relies entirely on compiler predefined macros such as `__INTEL_COMPILER`, `__APPLE__`, `__x86_64`, `_MSC_VER`, and `PSTL_USE_DEBUG`.

## Integration Points
- Included by `test_utils.h` and likely by PSTL algorithm tests elsewhere in the testsuite.
- Serves as a policy/configuration header rather than executable code.
- Encodes historical vendor-specific breakages so tests can branch without duplicating conditions.

## Risks
- The macros are version-fragile and can become stale as compilers evolve.
- A typo or missing predefined macro can silently misclassify an environment.
- Because the file only encodes exclusions, it can hide regressions if conditions remain enabled after underlying bugs are fixed.

## Test/Build Signals
- Build behavior changes through preprocessing only; there are no direct runtime signals.
- Successful use depends on downstream tests checking these macros consistently.
- The file is small but high leverage because it gates large amounts of PSTL test coverage.
