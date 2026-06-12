# Research: sources/llvm-project/flang-rt/unittests/Runtime/Stop.cpp

## Purpose
This file tests runtime APIs that terminate execution: normal `STOP`, `ERROR STOP`, `FAIL IMAGE`, `EXIT`, `ABORT`, and fatal user-error reporting.

## Important APIs/data structures
Tests use `CrashHandlerFixture`, gtest `EXPECT_EXIT` and `EXPECT_DEATH`, runtime APIs from `flang/Runtime/stop.h`, and `executionEnvironment.Configure` from `flang-rt/runtime/environment.h`. Environment behavior is altered with `putenv("NO_STOP_MESSAGE=1")`.

## Control flow
Each test invokes one terminating API inside a gtest exit/death assertion and checks the process exit code and expected stderr text. Some cases configure the execution environment after setting `NO_STOP_MESSAGE` to validate suppressed or modified stop messages.

## Dependencies
Dependencies include stop and environment runtime headers, `CrashHandlerFixture.h`, gtest, `<cstdlib>`, and `<cstring>`.

## Integration points
The file validates the runtime functions used by lowered Fortran program termination statements and error paths. It also checks environment-driven policy for printing stop messages.

## Risks
Process-exit tests can be platform-sensitive. Environment mutation is global within the child process, so tests rely on gtest isolation. Message wording is exact enough that diagnostic policy changes will require updates.

## Test/build signals
Passing tests indicate termination APIs exit with the right status and produce expected diagnostics. Failures can signal environment configuration, exit-code, or crash-handler regressions.
