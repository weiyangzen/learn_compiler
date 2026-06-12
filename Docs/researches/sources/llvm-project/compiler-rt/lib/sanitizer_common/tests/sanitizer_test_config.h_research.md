# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_test_config.h

## Purpose
This header centralizes sanitizer unit-test configuration and chooses the GoogleTest implementation wrapper.

## Important APIs/Data Structures
It enforces inclusion through `sanitizer_test_utils.h`, includes STL `vector`, `string`, and `map`, and selects either `dejagnu-gtest.h` when `SANITIZER_USE_DEJAGNU_GTEST` is set or regular `gtest/gtest.h` otherwise.

## Control Flow
The preprocessor rejects direct inclusion unless `INCLUDED_FROM_SANITIZER_TEST_UTILS_H` is defined, then resolves the test framework include path.

## Dependencies
It depends on the build defining sanitizer test macros and on either DejaGNU GoogleTest compatibility headers or standard GoogleTest.

## Integration Points
All sanitizer_common tests that include `sanitizer_test_utils.h` inherit this configuration, keeping test-framework selection consistent.

## Risks
Direct inclusion intentionally fails. Build systems must define the right macros and include paths for the selected test harness.

## Test/Build Signals
Successful compilation through `sanitizer_test_utils.h` indicates the sanitizer unit-test harness has a valid GoogleTest configuration.
