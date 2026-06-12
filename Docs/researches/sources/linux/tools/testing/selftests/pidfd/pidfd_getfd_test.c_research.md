# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_getfd_test.c

## Purpose
Tests `pidfd_getfd(2)` for fetching a file descriptor from another process, permission denial when ptrace is disabled, invalid arguments, unknown fds, and exit races.

## Important APIs/Data Structures
Defines `UNKNOWN_FD`, `UID_NOBODY`, `sys_kcmp()`, child setup helpers, fixture `child`, and tests `disable_ptrace`, `fetch_fd`, `test_unknown_fd`, `flags_set`, and `no_strange_EBADF`.

## Control Flow
Fixture setup creates a socketpair, forks a child, has the child create a memfd and send its fd number to the parent, then opens a pidfd for the child. Tests ask the child to disable dumpability for the permission case, fetch the memfd and compare with `kcmp(KCMP_FILE)`, request an impossible fd, pass invalid flags, and kill the child before calling `pidfd_getfd()` to ensure the race reports `ESRCH`.

## Dependencies
Depends on `pidfd_open`, `pidfd_getfd`, `memfd_create`, `kcmp`, socketpairs, ptrace/dumpability permissions, signals, poll, and kselftest harness macros.

## Integration Points
Validates pidfd-based fd extraction semantics used by debuggers, supervisors, and checkpoint/restore tooling.

## Risks
`kcmp()` may be unavailable and causes a skip for the identity check. Permission behavior depends on effective uid and capabilities; the test temporarily switches root to nobody for one case. The source has a compile-time skip path if `__NR_pidfd_getfd` is unavailable.

## Test/Build Signals
Passes show successful fd extraction and expected `EPERM`, `EBADF`, `EINVAL`, and `ESRCH` failures. If the syscall number is unavailable, the program exits with `KSFT_SKIP`.
