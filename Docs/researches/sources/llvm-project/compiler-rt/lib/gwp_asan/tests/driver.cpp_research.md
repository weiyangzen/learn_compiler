# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/driver.cpp

## Purpose
This file supplies the gtest/zxtest main entry point for the GWP-ASan unit test binary.

## Important APIs/Data Structures
Defines `main`, calls `testing::InitGoogleTest`, and returns `RUN_ALL_TESTS`.

## Control Flow
Program startup initializes the test framework with command-line arguments, then executes all registered tests.

## Dependencies
Depends on `tests/harness.h`, which abstracts gtest versus zxtest.

## Integration Points
Included in the `GWP_ASAN_UNITTESTS` CMake list as the test binary driver.

## Risks
The file assumes the selected test framework exposes gtest-compatible initialization and run APIs through the harness.

## Test/Build Signals
Successful linking provides a runnable GWP-ASan unit test executable.
