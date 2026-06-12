# Research: sources/linux/tools/testing/selftests/filesystems/epoll/epoll_wakeup_test.c

## Purpose
This file is a kselftest harness for epoll wakeup semantics. It exercises level-triggered and edge-triggered readiness, nested epoll instances, poll-on-epoll behavior, multi-waiter wakeups, signal-interrupted waits, `EPOLLONESHOT`, `EPOLLEXCLUSIVE`, and `epoll_pwait2`.

## Important APIs/Data Structures
The central helper structure is `struct epoll_mtcontext`, which stores epoll fds, socket fds, an atomic-ish `count`, and thread ids for multi-threaded wakeup tests. Later stress cases use `struct epoll60_ctx` and `struct epoll61_ctx` for eventfd-backed races. The file wraps `__NR_epoll_pwait2` with `sys_epoll_pwait2()` when libc does not provide it.

## Control Flow
Tests are declared with `TEST(epollN)` and run through `TEST_HARNESS_MAIN`. Early tests build simple socketpair/epoll graphs. Middle tests combine nested epoll descriptors, blocking waiters, emitters, and signal timeouts. The final tests reproduce race regressions with tight iteration loops, eventfd writers, and multiple waiter threads.

## Dependencies
It depends on pthreads, UNIX socketpairs, eventfd, poll, epoll, signals, raw syscall numbers, and `kselftest_harness.h`.

## Integration Points
The tests integrate with `tools/testing/selftests` as generated programs and validate kernel fs/event notification behavior that is consumed by user-space event loops.

## Risks
Many cases are race-sensitive and rely on sleeps, busy waits, or signal delivery, so slow or heavily loaded environments can expose timing flakiness. The raw `epoll_pwait2` wrapper reports syscall absence only through normal failure paths.

## Test/Build Signals
Success is reported by the kselftest harness. Build requires pthread linkage and kernel headers with epoll/eventfd definitions.
