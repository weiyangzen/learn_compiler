# Research: sources/linux/tools/testing/selftests/kvm/lib/assert.c

## Purpose
This file implements the KVM selftest assertion backend. It prints diagnostic context, emits a symbolic stack trace, handles access-denied skips, and terminates failed tests consistently.

## Important APIs/data structures
The exported function is `test_assert(bool exp, const char *exp_str, const char *file, unsigned int line, const char *fmt, ...)`. Internal helpers are `test_dump_stack()` and `_gettid()`. It uses `backtrace()`, `addr2line`, `system()`, and kselftest skip reporting.

## Control flow
If the expression is true, `test_assert()` returns immediately. On failure, it prints a standardized assertion header with file, line, expression, PID, TID, errno, and errno string, dumps a stack trace through an `addr2line` pipeline, prints optional formatted detail, and exits. If `errno == EACCES`, it reports a kselftest skip and exits with `KSFT_SKIP`; otherwise it exits with status 254.

## Dependencies
The file depends on `test_util.h`, glibc backtrace support from `execinfo.h`, `SYS_gettid`, and `kselftest.h`. The stack trace path assumes `/proc/$PPID/exe` points at the test executable.

## Integration points
All `TEST_ASSERT`, `TEST_FAIL`, and related KVM selftest assertion macros ultimately depend on this function for host-side failures. It is foundational for the rest of the library.

## Risks
The diagnostic command is assembled into a stack buffer and executed by the shell; it relies on expected address formatting and available `addr2line`. Stack traces are best-effort and skipped when too few frames are available.

## Test/build signals
Build requires libc backtrace support. Runtime signal is visible assertion output on stderr; permission failures should be reported as skips instead of hard failures.
