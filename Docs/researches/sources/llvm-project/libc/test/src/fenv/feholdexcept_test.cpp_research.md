# Research: sources/llvm-project/libc/test/src/fenv/feholdexcept_test.cpp

## Purpose
Verifies feholdexcept saves the current environment and disables traps while preserving enough state to restore trap behavior.

## Important APIs/Data Structures
Uses feholdexcept, fenv_t, FPUtil enable/disable/clear/raise/set_env, ASSERT_RAISES_FP_EXCEPT under trap-capable SSE builds, and EXCEPTS-like standard masks.

## Control Flow
For each exception it enables one trap, clears flags, calls feholdexcept, raises the exception without crashing, optionally restores the saved env in a death-test closure and expects a trap, then cleans up.

## Dependencies
Depends on FPUtil FEnvImpl, architecture macros, FPExceptMatcher, FEnvSafeTest, UnitTest, fenv_t, and excepts.h.

## Integration Points
Registered conditionally in fenv/CMakeLists.txt alongside enabled_exceptions_test because it can exercise SIGFPE behavior.

## Risks
Trap restore behavior is platform-sensitive and death-test closures run in separate threads in some harnesses, requiring set_env inside the closure.

## Test/Build Signals
Runtime signal is successful non-trapping raise after feholdexcept and optional expected FP exception after restoring the saved environment.
