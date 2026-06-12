# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win.h

## Purpose
Declares Windows-specific sanitizer interfaces that need to be visible outside the implementation file.

## Important APIs/Data Structures
- `bool IsHandledDeadlyException(DWORD exceptionCode)`: tests whether an SEH exception should be treated as a sanitizer-handled deadly exception based on runtime flags.

## Control Flow
The header only exposes the declaration; callers use it to gate exception processing before routing through heavier reporting/termination paths.

## Dependencies
Depends on Windows platform gating and sanitizer internal definitions.

## Integration Points
Included by Windows-specific signal/exception handling code in sanitizer runtimes that must check exception policy without pulling in the whole implementation.

## Risks
Minimal on its own. The semantic risk is that callers may assume full POSIX-like signal coverage even though Windows handling is mapped through SEH codes and sanitizer flags.

## Test/Build Signals
Successful compilation on `SANITIZER_WINDOWS` and runtime exception tests that confirm the declaration matches the implementation in `sanitizer_win.cpp`.
