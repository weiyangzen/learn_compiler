# Research: sources/linux/tools/testing/selftests/net/epoll_busy_poll.c

## Purpose
`epoll_busy_poll.c` is a kselftest harness program for the per-epoll busy-poll ioctl interface. It validates default parameter reads, invalid descriptor behavior, invalid parameter rejection, capability-gated budget handling, valid set/get behavior, and unknown ioctl rejection.

## Important APIs and Data Structures
The file defines a fallback `struct epoll_params` and ioctl numbers when headers are too old. It uses `FIXTURE(invalid_fd)` with a Unix datagram socket, and `FIXTURE(epoll_busy_poll)` with an epoll fd, parameter storage, an invalid pointer, and process capabilities.

Key APIs include `epoll_create1()`, `ioctl(EPIOCGPARAMS)`, `ioctl(EPIOCSPARAMS)`, `cap_get_proc()`, `cap_get_flag()`, `cap_set_flag()`, and `cap_set_proc()`.

## Control Flow
The invalid-fd test confirms both get and set ioctls fail with `ENOTTY` on a non-epoll socket. The main fixture creates an epoll instance and records current capabilities. `test_get_params` checks zero defaults and invalid pointer `EFAULT`. `test_set_invalid` checks nonzero padding, excessive usecs, invalid preference, privileged oversized budget success, unprivileged oversized budget `EPERM`, and invalid pointer `EFAULT`. `test_set_and_get_valid` writes valid params and reads them back. `test_invalid_ioctl` expects `EINVAL`.

## Dependencies
The test depends on kselftest harness headers, Linux epoll busy-poll ioctl support, and libcap headers/runtime. It expects to run with effective `CAP_NET_ADMIN` before the capability drop section.

## Integration Points
This is a direct ABI regression test for kernel epoll ioctl handling. It complements `busy_poller.c`, which applies the same ioctl in a traffic-oriented helper.

## Risks
The capability mutation affects the current process and must be restored correctly for later assertions. Hard-coded invalid pointer `0xdeadbeef` assumes it is unmapped. Running without `CAP_NET_ADMIN` fails an expectation rather than skipping that portion.

## Test and Build Signals
Build success requires libcap and current enough headers or fallback definitions. Runtime pass is expressed through kselftest harness assertions; failures identify the ioctl contract or errno that regressed.
