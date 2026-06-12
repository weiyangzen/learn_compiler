# Research: sources/llvm-project/libc/test/IntegrationTest/test.h

## Purpose
Defines lightweight assertion macros for freestanding libc integration tests.

## Important APIs/Data Structures
Important macros include `EXPECT_TRUE`, `ASSERT_TRUE`, `EXPECT_FALSE`, `ASSERT_FALSE`, `EXPECT_EQ`, `ASSERT_EQ`, errno assertions, and `TEST_MAIN`.

## Control Flow
Each macro checks a condition, writes a compact failure message to stderr through OSUtil I/O, and assertion forms exit with status 127; expectation forms continue.

## Dependencies
Includes: `src/__support/OSUtil/exit.h`, `src/__support/OSUtil/io.h`, `src/__support/macros/properties/architectures.h`.

## Integration Points
Used directly by integration test programs that cannot rely on the heavier unit-test framework.

## Risks
Because these helpers are shared, assertion semantics, matcher types, and platform guards can affect large parts of the test suite.

## Test/Build Signals
Signals are successful compilation of tests that instantiate these helpers and runtime failures showing accurate diagnostics.
