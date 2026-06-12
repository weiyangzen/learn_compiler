# Research: sources/linux/tools/testing/selftests/clone3/clone3.c

## Purpose
This selftest validates general `clone3()` argument handling. It checks simple process creation, namespace flags, accepted and rejected `struct clone_args` sizes, invalid exit signals, oversized argument payloads, and misuse of signal values in `flags`.

## Important APIs/Data Structures
The file defines `enum test_mode`, `call_clone3()`, `test_clone3()`, filter helpers `not_root()` and `no_timenamespace()`, `page_size_plus_8()`, and `struct test`. The `tests[]` matrix encodes name, flags, size, dynamic size function, expected result, mode, and optional skip filter.

## Control Flow
`main()` prints the kselftest header, sets the plan, calls `test_clone3_supported()`, then iterates `tests[]`. Each case builds clone3 arguments, optionally injects invalid `exit_signal` values or all-zero args, calls `sys_clone3()`, waits for successful children, and compares the return or negative errno with the expected result.

## Dependencies
It depends on `clone3_selftests.h`, Linux clone flags such as `CLONE_NEWPID` and `CLONE_NEWTIME`, root privileges for some namespace tests, and `/proc/self/ns/time` for time namespace detection.

## Integration Points
This is the broad clone3 smoke and validation test. Its header is shared with other clone3 tests and with cgroup utilities that need `CLONE_INTO_CGROUP`.

## Risks
Root-only namespace tests are skipped for non-root users. Expected errno values depend on kernel clone3 ABI behavior. The extended-argument tests intentionally pass sizes beyond the known struct to test zero-extension and `E2BIG`.

## Test/Build Signals
Each row in `tests[]` is a kselftest result. Skips indicate privilege or time namespace absence; failures show clone3 ABI regressions in size validation, flag validation, signal validation, or child creation.
