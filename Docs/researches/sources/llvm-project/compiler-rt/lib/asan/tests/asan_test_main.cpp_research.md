# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_test_main.cpp

## Purpose
This file provides the shared gtest entry point and default ASan runtime options for unit tests.

## Important APIs/Data Structures
It defines `extern "C" const char* __asan_default_options()` and `main`. The default options usually disable symbolization for speed; Apple additionally disables abort-on-error and syslog logging.

## Control Flow
At runtime ASan reads `__asan_default_options`. `main` sets `testing::GTEST_FLAG(death_test_style)` to `threadsafe`, initializes gtest, and runs all tests.

## Dependencies
It includes `asan_test_utils.h` and `sanitizer_common/sanitizer_platform.h`, and depends on gtest symbols from the test build.

## Integration Points
The CMake file includes this source in both instrumented and no-instrumentation ASan unit-test binaries. Its default options affect report behavior and performance across the suite.

## Risks
Changing defaults can affect death-test timing and expected report formatting. Apple-specific options are important because Darwin defaults would otherwise make tests slower or noisier.

## Test/Build Signals
Successful test startup, gtest discovery, and death-test execution in threadsafe mode confirm this entry point is linked and active.
