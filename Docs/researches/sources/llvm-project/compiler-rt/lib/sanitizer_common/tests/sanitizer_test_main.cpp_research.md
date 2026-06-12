# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_test_main.cpp

## Purpose
This file provides the main entry point for sanitizer_common GoogleTest binaries.

## Important APIs/Data Structures
It defines global `const char *argv0`, sets `testing::GTEST_FLAG(death_test_style)` to `threadsafe`, calls `testing::InitGoogleTest`, initializes sanitizer common flag defaults with `SetCommonFlagsDefaults`, and runs `RUN_ALL_TESTS`.

## Control Flow
At startup it records the executable path, configures GoogleTest death-test behavior, initializes tests, resets sanitizer common flags, then delegates to GoogleTest.

## Dependencies
The file depends on GoogleTest and `sanitizer_common/sanitizer_flags.h`.

## Integration Points
Other tests use `argv0` to locate companion binaries or the current executable. Common flag initialization ensures runtime defaults are known before tests run.

## Risks
Changing death-test style can affect tests that expect subprocess isolation. `argv0` availability is a shared global assumption.

## Test/Build Signals
A linked test binary using this file should start GoogleTest reliably and provide consistent sanitizer_common flag defaults.
