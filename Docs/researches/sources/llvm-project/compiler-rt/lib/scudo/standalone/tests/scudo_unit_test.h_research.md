# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/scudo_unit_test.h

## Purpose
This header normalizes Scudo unit tests across gtest and Fuchsia zxtest environments and defines common skip/death-test compatibility macros.

## Important APIs/Data Structures
It aliases `Test` to either `::zxtest::Test` or `::testing::Test`, defines `TEST_SKIP`, `TEST_HAS_FAILURE`, fallback `EXPECT_DEATH`, fallback `EXPECT_STREQ`, `SKIP_ON_FUCHSIA`, `SKIP_NO_DEBUG`, and `SCUDO_NO_TEST_MAIN` for Fuchsia. It declares the global `UseQuarantine` flag.

## Control Flow
Preprocessor branches inspect `SCUDO_FUCHSIA`, `SCUDO_DEBUG`, and whether test macros such as `EXPECT_DEATH`/`ASSERT_DEATH` are available. Missing death-test support degrades to either an `ASSERT_DEATH` wrapper or a no-op.

## Dependencies
The header includes `platform.h` and then either `<zxtest/zxtest.h>` or `gtest/gtest.h` depending on platform.

## Integration Points
Every listed Scudo test source includes this shim. It provides a consistent fixture base, skip syntax, death-test semantics, and failure-check hook for printing allocator diagnostics.

## Risks
Fallback no-op `EXPECT_DEATH` means some negative-path tests can silently lose enforcement on platforms without death-test support. The `TEST_HAS_FAILURE` abstraction must remain compatible with both frameworks.

## Test/Build Signals
Successful compilation of all tests through this header confirms the active test framework selection and macro compatibility. Behavior differs substantially between Fuchsia and non-Fuchsia builds.
