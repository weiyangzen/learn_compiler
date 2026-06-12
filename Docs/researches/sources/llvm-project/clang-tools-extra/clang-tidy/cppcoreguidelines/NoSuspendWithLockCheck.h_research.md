# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/NoSuspendWithLockCheck.h

## Purpose
Declares the C++20 check that flags coroutine suspension with lock guard objects alive.

## Important APIs/data structures
Stores semicolon-separated `LockGuards`, gates on C++20, and overrides option storage, matcher registration, and diagnostics.

## Control flow
Construction initializes the configured lock guard template names consumed by the implementation matcher.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and module registration.

## Risks
Only template specializations whose declarations match configured regex names are considered lock guards.

## Test/build signals
Tests should verify default lock list, custom lock list, option storage, and C++20 availability.

## Additional scope note
The `LockGuards` option is the contract between project-specific synchronization wrappers and the CFG-based implementation that decides whether a suspension happens while a guard is alive.
