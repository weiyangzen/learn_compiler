# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_info_test.c

## Purpose
Exercises `PIDFD_GET_INFO` semantics for live, exited, reaped, and multithreaded tasks, including supported-field discovery and thread-group transitions across `execve`.

## Important APIs/Data Structures
Uses `FIXTURE(pidfd_info)` with pidfds, socketpairs, child/thread identifiers, and `struct pidfd_info` masks. Key calls are `sys_pidfd_open`, `sys_pidfd_send_signal`, `sys_pidfd_get_info`, `poll`, `pthread_create`, `waitpid`, and kselftest harness assertions.

## Control Flow
Fixture setup forks a child and opens a pidfd. Individual tests query info before and after signals, exits, reaping, polling readiness, thread creation, leader exit, and exec from either leader or non-leader threads. The final standalone tests validate supported-mask handling.

## Dependencies
Depends on pidfd syscalls from `pidfd.h`, kselftest harness macros, pthreads, process signals, wait state, sockets for synchronization, `/proc`-visible task identity, and kernel `PIDFD_GET_INFO` support.

## Integration Points
Integrates with the pidfd selftest suite as a harness binary. It is a direct userspace contract check for kernel pidfs/pidfd info reporting and for thread-group identity fields exposed through pidfds.

## Risks
Highly timing-sensitive around thread exit, exec, and signal delivery. Kernel support may be partial, so mask negotiation and expected `EINVAL`/unsupported behavior must be interpreted carefully. Cleanup must reap children and close pidfds to avoid leaking tasks into later tests.

## Test/Build Signals
Built by the pidfd selftest Makefile and run through kselftest. Passing signals are harness `ok` results for every fixture case; failures identify mismatched fields, unexpected pidfd readiness, bad wait status, or unsupported syscall behavior.
