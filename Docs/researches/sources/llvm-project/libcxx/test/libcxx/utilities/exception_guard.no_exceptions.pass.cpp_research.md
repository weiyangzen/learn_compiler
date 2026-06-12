# Research: sources/llvm-project/libcxx/test/libcxx/utilities/exception_guard.no_exceptions.pass.cpp

## Purpose
Ensures `std::__exception_guard` can be constructed, moved, and completed when exceptions are disabled.

## Important APIs/Data Structures
`std::__make_exception_guard`, move construction, and `__complete`.

## Control Flow
`main` creates a guard from an empty lambda, moves it to another guard, completes the moved guard, and returns success.

## Dependencies
Includes private `<__utility/exception_guard.h>` and `<utility>`; compiled with `-fno-exceptions`; unsupported in C++03.

## Integration Points
Covers the no-exceptions non-asserting path when guards are correctly completed.

## Risks
Does not validate rollback because exceptions are disabled; the companion assertion test covers incomplete guards in debug mode.

## Test/Build Signals
Passing means the no-exceptions implementation supports move and completion without requiring EH runtime.
