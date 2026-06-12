# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_test.c

## Purpose
Broad pidfd regression test covering `pidfd_send_signal`, pid recycling resistance, thread signaling, and pidfd polling across exec and leader-exit scenarios.

## Important APIs/Data Structures
Defines `pidfd_clone`, `send_signal`, thread worker helpers, epoll/poll constants, and several `test_pidfd_*` functions. Uses raw `clone` with `CLONE_PIDFD`, `pidfd_send_signal`, pthreads, epoll, mmap stacks, wait APIs, and kselftest result helpers.

## Control Flow
`main` plans and runs support probing, simple signal success, exited-pidfd failure, recycled-pid failure, and poll tests. Child and thread helpers coordinate sleeps, signals, exec, leader exit, and waitpid variations to validate each pidfd lifecycle edge.

## Dependencies
Depends on Linux clone/pidfd syscalls from `pidfd.h`, pthreads, epoll, process signals, mmap stacks, wait semantics, and kselftest reporting.

## Integration Points
Acts as the central standalone pidfd behavior test in the selftest suite, complementing focused files for open, info, wait, setns, and pidfs attributes.

## Risks
Races are possible around PID reuse, signal delivery, and poll readiness. The test intentionally creates many children to force reuse pressure, which can be slow or sensitive to pid_max and host load.

## Test/Build Signals
Success is zero exit with all planned kselftest checks passing. Build errors indicate missing kernel headers/syscall wrappers; runtime failures are strong signals of pidfd lifecycle or signal ABI regressions.
