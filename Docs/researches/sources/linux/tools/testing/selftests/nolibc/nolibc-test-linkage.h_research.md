# Research: sources/linux/tools/testing/selftests/nolibc/nolibc-test-linkage.h

## Purpose
Declares the small linkage-test API shared between `nolibc-test.c` and `nolibc-test-linkage.c`.

## Important APIs/Data Structures
Declares `void *linkage_test_errno_addr(void)` and `extern int linkage_test_constructor_test_value`. The include guard is `_NOLIBC_TEST_LINKAGE_H`.

## Control Flow
There is no runtime control flow in the header. It lets the main test call into a separate object and inspect constructor state.

## Dependencies
Depends only on C linkage conventions. The definitions live in `nolibc-test-linkage.c`.

## Integration Points
Included by both the provider source and the main nolibc test program, making it the contract for startup/linkage assertions.

## Risks
The header is intentionally minimal; any signature mismatch would break compilation or produce a wrong startup test. It does not protect consumers from using the constructor variable before constructors run.

## Test/Build Signals
Successful compilation confirms declarations match the implementation. Runtime validation happens through `linkage_errno` and `linkage_constr` in `nolibc-test.c`.
