# Research: sources/linux/tools/testing/selftests/net/af_unix/scm_pidfd.c

## Purpose
This kselftest validates AF_UNIX pidfd credential passing. It checks `SCM_PIDFD` alongside `SCM_CREDENTIALS`, `SO_PASSPIDFD`, and `SO_PEERPIDFD` for stream and datagram sockets, with pathname and abstract addresses, including the case where the sender has already exited.

## Important APIs/Data Structures
Key structures are `struct cmsg_data`, `struct sock_addr`, and the `scm_pidfd` fixture. The test uses ancillary messages (`SCM_PIDFD`, `SCM_CREDENTIALS`), `SO_PASSCRED`, `SO_PASSPIDFD`, `SO_PEERCRED`, `SO_PEERPIDFD`, `PIDFD_GET_INFO`, shared anonymous `mmap`, and `/proc/self/fdinfo` parsing.

## Control Flow
Setup allocates shared client address storage. The parent binds a server, forks a client, and synchronizes through a pipe. The child connects, enables credential/pidfd passing, receives a parent message, validates the parent's pidfd, sends a byte back, optionally checks peer credentials for streams, and exits with a known code. The parent waits for that exit, enables pidfd passing on its endpoint, receives the child message, and verifies the passed pidfd exposes the expected exit status.

## Dependencies
Runtime depends on pidfd support, `PIDFD_GET_INFO`, AF_UNIX credential passing, abstract/pathname sockets, and `/proc` fdinfo. It includes the pidfd selftest header.

## Integration Points
The test integrates AF_UNIX selftests with pidfd UAPI coverage. It is built by the AF_UNIX Makefile.

## Risks
System kernels without `SO_PASSPIDFD` or `PIDFD_GET_INFO` will fail. The fixture teardown kills the child unconditionally, so process-state handling must stay careful.

## Test/Build Signals
Pass means both live-parent and dead-child pidfds resolve to expected PIDs or exit status. Failures identify cmsg truncation, missing pidfd cmsg, bad credential association, or unsupported pidfd ioctl behavior.
