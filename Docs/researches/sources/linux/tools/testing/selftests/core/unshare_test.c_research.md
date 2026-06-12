# Research: sources/linux/tools/testing/selftests/core/unshare_test.c

## Purpose
Validates that unshare(CLONE_FILES) fails with EMFILE when a shared descriptor table contains an fd above a restored fs.nr_open limit.

## Important APIs/Data Structures
Uses kselftest harness macros, /proc/sys/fs/nr_open, getrlimit/setrlimit(RLIMIT_NOFILE), dup2(), sys_clone3(CLONE_FILES), unshare(CLONE_FILES), and waitpid().

## Control Flow
The test reads fs.nr_open, temporarily raises it and RLIMIT_NOFILE, duplicates stderr to an fd beyond the old limit, clones a child sharing the fd table, restores fs.nr_open in the child, and expects unshare(CLONE_FILES) to fail with errno EMFILE.

## Dependencies
Requires root-like permission to write /proc/sys/fs/nr_open and raise RLIMIT_NOFILE, plus clone3 support and a writable procfs sysctl.

## Integration Points
Covers core files_struct unshare behavior and its interaction with global nr_open limits. It uses clone3_selftests.h for the syscall wrapper and kselftest_harness.h for reporting.

## Risks
The test changes a global sysctl and must restore it on all error paths; interruption or unexpected write failure can leave fs.nr_open changed. It also assumes dup2() can allocate nr_open+64 after limit expansion.

## Test/Build Signals
Pass requires the child to exit success after observing EMFILE; harness failures point at sysctl access, limit adjustment, clone creation, or incorrect unshare error handling.
