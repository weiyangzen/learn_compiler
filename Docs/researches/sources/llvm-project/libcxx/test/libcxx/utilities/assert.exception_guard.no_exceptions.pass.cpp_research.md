# Research: sources/llvm-project/libcxx/test/libcxx/utilities/assert.exception_guard.no_exceptions.pass.cpp

## Purpose
Checks debug hardening assertion behavior for `std::__exception_guard` when exceptions are disabled and a guard is not completed.

## Important APIs/Data Structures
`std::__make_exception_guard` and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
`main` creates an exception guard from an empty lambda without completing it; with `-fno-exceptions` and debug hardening this must assert.

## Dependencies
Includes private `<__utility/exception_guard.h>` and `check_assertion.h`; requires unix headers, C++11+, debug hardening, and `-fno-exceptions`.

## Integration Points
Covers the no-exceptions policy path for libc++'s transaction rollback guard.

## Risks
Only runs in debug hardening mode and depends on verbose abort availability. It intentionally tests assertion behavior, not rollback behavior.

## Test/Build Signals
Passing means an incomplete guard is rejected when exception handling is unavailable.
