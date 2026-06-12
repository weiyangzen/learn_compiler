# Research: sources/linux/tools/testing/selftests/timens/log.h

## Purpose
Shared logging and kselftest-result macros for time namespace tests.

## Important APIs/Data Structures
Defines `pr_msg`, `pr_p`, `pr_err`, `pr_fail`, and `pr_perror`; wraps kselftest result output and errno-aware formatting.

## Control Flow
Included C files call these macros on setup, syscall, and assertion failures to produce consistent messages and return values.

## Dependencies
Depends on kselftest helper macros and standard errno formatting through `%m` in libc printf family.

## Integration Points
Integrated by most timens C tests to keep failure formatting consistent.

## Risks
Macro wrappers can hide control-flow details because they expand to return-value expressions in callers. `%m` is a GNU extension matching the `_GNU_SOURCE` usage in these tests.

## Test/Build Signals
No standalone build; verified by successful compilation of timens tests that include it.
