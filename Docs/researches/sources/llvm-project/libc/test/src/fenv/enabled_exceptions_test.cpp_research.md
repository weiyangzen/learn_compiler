# Research: sources/llvm-project/libc/test/src/fenv/enabled_exceptions_test.cpp

## Purpose
Verifies that enabled floating-point exceptions interact correctly with feraiseexcept and exception flags.

## Important APIs/Data Structures
Uses feclearexcept, feraiseexcept, fetestexcept, fputil enable/disable_except, ASSERT_RAISES_FP_EXCEPT under trap-capable SSE builds, and EXCEPTS/ALL_EXCEPTS from excepts.h.

## Control Flow
For each exception, the test disables all traps, enables one exception, clears flags, raises all other exceptions when safe, optionally death-tests raising the enabled one, then cleans up traps and flags.

## Dependencies
Depends on FPUtil FEnvImpl, architecture macros, FEnvSafeTest, FPExceptMatcher, fenv macros, signal.h, and excepts.h.

## Integration Points
Registered conditionally by fenv/CMakeLists.txt because it can raise SIGFPE. It validates the trap-facing side of the fenv implementation.

## Risks
Trap behavior is architecture, sanitizer, and test-framework sensitive; death-test closures must re-enable exceptions in their own thread.

## Test/Build Signals
Runtime signal is no trap for disabled exceptions, flags set for raised non-enabled exceptions, optional expected FP exception trap, and clean fenv cleanup.
