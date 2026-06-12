# Research: sources/linux/tools/testing/selftests/acct/acct_syscall.c

## Purpose
Tests that the `acct()` system call can enable process accounting and record a terminated child process.

## Important APIs/Data Structures
Uses kselftest APIs (`ksft_print_header()`, `ksft_set_plan()`, `ksft_test_result_*()`, `ksft_exit_*()`), libc file APIs, `acct()`, `fork()`, `wait()`, `fseek()`, and `ftell()`.

## Control Flow
`main()` requires root, creates `process_log`, calls `acct(filename)`, forks a child, waits in the parent, checks that the accounting file grew, disables accounting with `acct(NULL)`, and reports one pass/fail test.

## Dependencies
Depends on process accounting kernel support, root permissions, writable current directory, and kselftest headers.

## Integration Points
Built as the acct selftest binary by the local Makefile and executed through kselftest runners.

## Risks
The code checks `errno` after `acct()` without clearing it first, so stale errno could confuse diagnostics. It leaves cleanup of `process_log` to the environment and returns 1 from the child path without explicit child work.

## Test/Build Signals
Rootless runs skip. A pass requires a non-empty accounting output file after child termination.
