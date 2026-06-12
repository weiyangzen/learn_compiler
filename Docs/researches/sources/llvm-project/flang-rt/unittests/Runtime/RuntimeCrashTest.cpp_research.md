# Research: sources/llvm-project/flang-rt/unittests/Runtime/RuntimeCrashTest.cpp

## Purpose
This file validates runtime crash handling and selected fatal diagnostics. It ensures unit-test fixtures can catch runtime aborts and that misuse of I/O or intrinsic APIs produces expected messages.

## Important APIs/data structures
Tests derive from `CrashHandlerFixture`. They use `Fortran::runtime::Terminator`, `ASSERT_DEATH`, I/O cookies from `IONAME(BeginInternalFormattedOutput)`, output APIs, and the transformational intrinsic `RTNAME(Pack)`. `MakeArray` constructs mismatched array and mask descriptors for conformity-error testing.

## Control flow
The terminator tests directly call `Crash` and `CheckFailed`. I/O tests first perform a valid write, then intentionally overrun a too-small internal output buffer and assert the fatal message. The intrinsic test passes incompatible `PACK` arguments and checks the conformity diagnostic.

## Dependencies
Dependencies include `CrashHandlerFixture.h`, `tools.h`, `flang-rt/runtime/terminator.h`, `flang/Runtime/io-api.h`, `flang/Runtime/transformational.h`, and gtest.

## Integration points
The file supports all other runtime death tests by proving the crash fixture and fatal message path work as expected. It also verifies public runtime diagnostics for I/O buffer overruns and transformational intrinsic conformity errors.

## Risks
Death tests are sensitive to platform process handling, regex text, and crash-handler installation. Exact diagnostics can change independently of runtime behavior. If gtest death tests are disabled or configured differently, these tests may not run as intended.

## Test/build signals
Passing tests indicate fatal paths are captured and emit stable diagnostics. Failures can reflect changed messages, crash fixture regressions, or real runtime checks failing to trigger.
