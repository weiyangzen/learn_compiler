# Research: sources/llvm-project/flang-rt/unittests/Runtime/CrashHandlerFixture.h

## Purpose
Declares a GoogleTest fixture that registers a custom flang runtime crash handler for tests expecting runtime termination.

## Important APIs/data structures
Defines `struct CrashHandlerFixture : testing::Test` with an overridden `SetUp` method.

## Control flow
Tests inherit from this fixture. GoogleTest calls `SetUp` before each test, and the implementation registers the crash handler on the first use.

## Dependencies
Depends on `<gtest/gtest.h>`. The implementation depends on runtime terminator support.

## Integration points
Used by several runtime unit tests that need `ASSERT_DEATH` checks or controlled runtime error handling.

## Risks
Because crash-handler registration is global, tests that need the default terminator behavior should avoid this fixture or account for the registered handler.

## Test/build signals
Header correctness is signaled by successful compilation of dependent test files and death-test behavior in the runtime test binary.
