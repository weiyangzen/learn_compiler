# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/utilities.cpp

## Purpose
This death test validates the observable behavior of GWP-ASan utility checks. It confirms that failed checks terminate and print the expected message, including signed error-code formatting.

## Important APIs/Data Structures
The file imports `gwp_asan::check` and `gwp_asan::checkWithErrorCode` from `gwp_asan/utilities.h`. It uses GTest-style `TEST` and `EXPECT_DEATH` macros from the local harness.

## Control Flow
`CheckPrintsAsExpected` first expects `check(false, "Hello world")` to die with the message. It then calls `check(true, ...)` as a non-crashing path. Finally it verifies `checkWithErrorCode(false, ...)` for positive and negative integer error codes.

## Dependencies
The test depends on `gwp_asan/utilities.h` for inline check wrappers and on the platform-specific `die` implementations linked elsewhere in GWP-ASan. It also depends on the harness death-test support.

## Integration Points
The file links the utility header contract to test-visible process termination behavior. It is a regression point for formatting changes in `dieWithErrorCode` and for death-test compatibility.

## Risks
Death tests are sensitive to exact output regular expressions and platform behavior around process termination. Any message wording or formatting change in the implementation will break this test even if termination still occurs.

## Test/Build Signals
The main signal is the `UtilitiesDeathTest.CheckPrintsAsExpected` test. Build success also confirms the inline utilities remain usable from C++ tests without extra includes beyond the public utility header and harness.
