# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_unit_test_main.cpp

## Purpose
This file provides the main entry point for TSan internal unit tests.

## Important APIs/data structures
It uses `testing::InitGoogleTest` and `RUN_ALL_TESTS`.

## Control flow
`main` initializes gtest with command-line arguments and returns the result of running all registered unit tests.

## Dependencies
It depends only on gtest for test discovery and execution.

## Integration points
This source is included in the `TsanUnitTest` binary defined by the unit CMake file.

## Risks
Minimal risk; changes here affect the entire unit-test executable startup.

## Test/build signals
Successful unit-test binary execution begins at this entry point.
