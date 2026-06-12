# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_poll_test.c

## Purpose
Checks the minimal poll contract for pidfds: pidfds should become readable when the referenced child exits and should not report readiness before that point.

## Important APIs/Data Structures
Uses `pollfd`, `poll`, `fork`, `waitpid`, `sys_pidfd_open`, `SIGALRM` timeout handling, and kselftest plan/result APIs.

## Control Flow
`main` forks a child, opens a pidfd, polls it around the child lifecycle, verifies timeout behavior while the child is alive, waits for child termination, then confirms the pidfd reports `POLLIN` after exit.

## Dependencies
Depends on pidfd syscall wrappers from `pidfd.h`, POSIX process control, signals, and `kselftest.h` result reporting.

## Integration Points
Integrates as a simple pidfd kselftest binary that isolates pidfd readiness semantics from the larger pidfd signaling tests.

## Risks
The alarm guard protects against hangs but can turn scheduler stalls into failures. Incorrect child cleanup or unexpected signal interruption can obscure the actual pidfd poll result.

## Test/Build Signals
Build requires pidfd headers and libc polling support. Runtime pass is a zero exit with planned kselftest successes; failures show early readiness, missing readiness after exit, or syscall unsupported errors.
