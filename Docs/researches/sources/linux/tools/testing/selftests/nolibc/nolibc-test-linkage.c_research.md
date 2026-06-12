# Research: sources/linux/tools/testing/selftests/nolibc/nolibc-test-linkage.c

## Purpose
Provides cross-translation-unit checks for nolibc linkage, especially whether `errno` resolves consistently and whether constructors from a separate object file run.

## Important APIs/Data Structures
Exports `linkage_test_errno_addr()` and `linkage_test_constructor_test_value`. Two constructor functions OR bits into the exported constructor state.

## Control Flow
At program startup the two constructor functions run before `main`, setting bits 0 and 1. During the startup test in `nolibc-test.c`, the test calls `linkage_test_errno_addr()` and compares the constructor value against `0x3`.

## Dependencies
Depends on `nolibc-test-linkage.h`, `<errno.h>`, compiler support for `__attribute__((constructor))`, and the final test link including this object beside `nolibc-test.c`.

## Integration Points
Integrated directly by `nolibc-test.c` startup tests to verify behavior that cannot be proven inside a single translation unit.

## Risks
Constructor support varies across link modes and ABIs; failures can indicate startup/linker issues rather than libc function bugs. The errno address comparison is sensitive to libc and nolibc errno implementation details.

## Test/Build Signals
The relevant runtime lines are `linkage_errno` and `linkage_constr` in the nolibc startup group, with success when the errno address matches and constructor bits equal `0x3`.
