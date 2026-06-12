# Research: sources/llvm-project/libc/test/UnitTest/FPExceptMatcher.cpp

## Purpose
Implements libc test framework support in `FPExceptMatcher.cpp`.

## Important APIs/Data Structures
Primary callable(s): `void sigfpeHandler([[maybe_unused]] int sig)`.

## Control Flow
Installs signal/exception handling support around floating-point exception tests and reports whether the expected exception behavior occurred.

## Dependencies
Includes: `FPExceptMatcher.h`, `src/__support/macros/config.h`, `test/UnitTest/ExecuteFunction.h`, `test/UnitTest/Test.h`, `hdr/types/fenv_t.h`, `src/__support/FPUtil/FEnvImpl.h`, `setjmp.h`, `signal.h`.

## Integration Points
Used by libc test targets declared in the nearby CMake files and included by unit or integration test translation units.

## Risks
Framework regressions affect many tests at once; common risks include misleading diagnostics, platform-specific process behavior, and accidental dependency on hosted libc facilities.

## Test/Build Signals
The primary signal is successful build and execution of `libc-unit-tests`, hermetic tests, or integration tests that depend on this helper.
