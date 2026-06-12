# Research: sources/llvm-project/flang-rt/unittests/Runtime/CrashHandlerFixture.cpp

## Purpose
Installs a custom runtime crash handler for gtest fixtures so death tests can observe deterministic crash output.

## Important APIs/data structures
Defines `CatchCrash`, a noreturn crash handler matching `Terminator::RegisterCrashHandler`, and implements `CrashHandlerFixture::SetUp`.

## Control flow
On first fixture setup, `SetUp` registers `CatchCrash` with the runtime terminator. When the runtime crashes during a death test, `CatchCrash` formats the variadic message, prints the active gtest case name, source location, and message to stderr, then exits with failure.

## Dependencies
Depends on `CrashHandlerFixture.h`, runtime `terminator.h`, standard variadic formatting, process exit, and GoogleTest's current test information.

## Integration points
Runtime tests that inherit `CrashHandlerFixture` use this to convert runtime crashes into assertable death-test output. Format, array-constructor, buffer, I/O, and extension tests rely on it.

## Risks
The registration flag is process-static and intentionally global. The variable name has a typo (`isCrashHanlderRegistered`) but behavior is unaffected. Death-test output depends on stderr formatting.

## Test/build signals
No direct test case is defined here; successful linkage and predictable `ASSERT_DEATH` messages in dependent tests are the signal.
