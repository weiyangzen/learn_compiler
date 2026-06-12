# Research: sources/linux/tools/testing/selftests/net/af_unix/msg_oob.c

## Purpose
This kselftest documents and verifies AF_UNIX `SOCK_STREAM` urgent-data behavior. It compares AF_UNIX with TCP for `MSG_OOB`, `MSG_PEEK`, `SO_OOBINLINE`, `SIOCATMARK`, `SIGURG`, `EPOLLPRI`, reset behavior, and replacement of old urgent data.

## Important APIs/Data Structures
The fixture stores four sockets: AF_UNIX sender/receiver and TCP sender/receiver, plus a `signalfd` and two `epoll` fds. Variants toggle peeking. Helper macros wrap `send`, `recv`, `epoll_wait`, `setsockopt(SO_OOBINLINE)`, `ioctl(SIOCATMARK)`, and receiver-close reset checks.

## Control Flow
Setup creates an AF_UNIX nonblocking socketpair, a loopback TCP pair, configures `FIOSETOWN` and blocked `SIGURG` delivery through signalfd, and registers receivers for `EPOLLPRI`. Each test sends normal or urgent bytes, checks urgent notification state, receives with normal/OOB/peek modes, optionally enables inline OOB, and closes receivers to verify whether senders observe EOF or `ECONNRESET`.

## Dependencies
It depends on AF_UNIX urgent data support, TCP loopback for comparison, signalfd, epoll, socket ioctls, and kselftest harness.

## Integration Points
The AF_UNIX Makefile builds this binary. The test is a regression specification for AF_UNIX stream semantics relative to established TCP behavior.

## Risks
Some TCP behavior intentionally differs and is gated with `tcp_incompliant`; maintainers need to distinguish intentional AF_UNIX assertions from comparison-only checks. Nonblocking reads make expected `EAGAIN` sensitive to queue state.

## Test/Build Signals
Pass signals are all kselftest assertions across both peek variants. Failures point to changed urgent-data queue handling, notification delivery, inline behavior, or reset behavior.
