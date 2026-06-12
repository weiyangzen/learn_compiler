# Research: sources/llvm-project/libc/test/src/fenv/exception_flags_test.cpp

## Purpose
Tests saving, restoring, and querying floating-point exception flag objects.

## Important APIs/Data Structures
Uses fegetexceptflag, fesetexceptflag, fetestexceptflag, fexcept_t, fputil raise/clear/test_except, and EXCEPTS.

## Control Flow
For each exception it raises a flag, saves all flags, clears the exception, restores from fexcept_t, and compares fetestexceptflag to current FPUtil state. It then checks distinct saved invalid versus overflow/inexact flag sets.

## Dependencies
Depends on FPUtil FEnvImpl, fexcept_t header, FEnvSafeTest, UnitTest, and excepts.h.

## Integration Points
Covers the fexcept_t object path registered by fenv/CMakeLists.txt as exception_flags_test.

## Risks
Some exceptions can imply FE_INEXACT, so cleanup clears all flags. Exact flag-object representation remains opaque and is only tested through public APIs.

## Test/Build Signals
Runtime signal is successful save/restore/test for each exception and combined overflow/inexact filtering.
