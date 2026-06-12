# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_main.cpp

## Purpose
Provides the RTSan unit-test executable entry point and test-specific default runtime options.

## Important APIs/Data Structures
Defines weak-overriding `__rtsan_default_options()` and `main`. Uses `testing::GTEST_FLAG(death_test_style)`, `testing::InitGoogleTest`, `RUN_ALL_TESTS`, and sanitizer platform macros.

## Control Flow
Default options return faster test settings: symbolization disabled generally, and on Darwin abort/syslog/interceptor verification adjusted. `main` sets death tests to `threadsafe`, initializes GoogleTest, and runs all tests.

## Dependencies
Depends on `sanitizer_common/sanitizer_platform.h`, `sanitizer_test_utils.h`, and gtest provided through compiler-rt test configuration.

## Integration Points
Included in both instrumented and non-instrumented RTSan test source sets. Its `__rtsan_default_options` is parsed by `rtsan_flags.cpp` before `RTSAN_OPTIONS`.

## Risks
Test-specific defaults can hide issues involving symbolization or interceptor verification. Death test style affects process/thread behavior and runtime initialization timing.

## Test/Build Signals
Every RTSan unit test binary depends on this file for startup. Expected exit-code and stderr matching in tests assumes these default options are active.

