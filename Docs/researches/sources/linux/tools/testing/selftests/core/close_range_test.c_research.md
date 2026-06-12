# Research: sources/linux/tools/testing/selftests/core/close_range_test.c

## Purpose
Exercises the close_range(2) syscall and related fd-table behavior, including plain close, CLOSE_RANGE_UNSHARE, CLOSE_RANGE_CLOEXEC, sparse descriptor tables, syzbot regressions, bitmap truncation, and F_CREATED_QUERY.

## Important APIs/Data Structures
Uses kselftest harness TEST/ASSERT/EXPECT macros, a local sys_close_range() syscall wrapper, sys_clone3() from clone3_selftests.h, fcntl F_DUPFD_QUERY/F_CREATED_QUERY, RLIMIT_NOFILE, dup2(), waitpid(), and descriptor arrays sized to 101 entries.

## Control Flow
Each TEST opens or duplicates descriptors, optionally forks a CLONE_FILES child, applies close_range() over selected bounds, and validates descriptor liveness or FD_CLOEXEC flags with fcntl(). Regression cases create large fd gaps and repeat child checks to catch table-copy and bitmap bugs.

## Dependencies
Requires /dev/null, __NR_close_range, clone3 support for shared fd-table tests, Linux close_range flags, and current kernel fcntl query commands; unsupported syscalls or flags are skipped where explicitly probed.

## Integration Points
Integrates with the core selftest target through TEST_HARNESS_MAIN and shares clone3 helper definitions with ../clone3/clone3_selftests.h. It validates VFS/files fd-table behavior visible to user space.

## Risks
Tests mutate RLIMIT_NOFILE and create temporary files named aaaa_N in the current directory. Behavior depends on kernel support for newer fcntl commands; older kernels may return EINVAL and are tolerated in query checks.

## Test/Build Signals
Pass is indicated by all kselftest assertions succeeding; skip paths cover missing /dev/null, missing close_range(), or missing CLOSE_RANGE_CLOEXEC. Failures usually identify incorrect descriptor closure, CLOEXEC propagation, or fd-table copy accounting.
