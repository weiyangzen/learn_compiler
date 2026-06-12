# Research: sources/llvm-project/compiler-rt/lib/nsan/tests/nsan_unit_test_main.cpp

## Purpose
This file provides the GoogleTest entry point for NSan unit tests.

## Important APIs/Data Structures
It uses `testing::GTEST_FLAG(death_test_style)`, `testing::InitGoogleTest`, and `RUN_ALL_TESTS()`. It declares no NSan-specific data structures.

## Control Flow
`main` sets death tests to `threadsafe`, initializes GoogleTest from `argc`/`argv`, runs all registered tests, and returns the result.

## Dependencies
The direct dependency is `gtest/gtest.h`. Runtime behavior depends on linked test files, primarily `NSanUnitTest.cpp`.

## Integration Points
The CMake test target links this file with NSan unit tests and GoogleTest sources. It mirrors the MSan unit-test main pattern.

## Risks
Changing death-test style can alter subprocess/thread behavior for future tests that exercise fatal sanitizer diagnostics. Otherwise the file is low risk.

## Test/Build Signals
Successful test executable startup and a GoogleTest summary are the main signals. Exit code comes directly from `RUN_ALL_TESTS()`.
