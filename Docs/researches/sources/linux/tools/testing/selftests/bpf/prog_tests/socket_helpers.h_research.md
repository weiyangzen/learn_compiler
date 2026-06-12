# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/socket_helpers.h

## Purpose
This header provides reusable socket utilities for BPF selftests, especially sockmap and socket-lifecycle tests. It centralizes checked wrappers, loopback address initialization, pair creation, timeout-based accept/recv, and socket kind formatting.

## Important APIs/data structures
Important macros include `SOCK_TYPE_MASK`, `IO_TIMEOUT_SEC`, `take_fd`, `FAIL*`, `xaccept_nonblock`, `xbind`, `xconnect`, `xsetsockopt`, `xsend`, `xrecv_nonblock`, and `xsocket`. Inline APIs initialize loopback addresses for IPv4, IPv6, Unix, and vsock, enable reuseport BPF, create listening loopback sockets, poll connect/read readiness, create connected pairs, create two pairs, and convert a socket FD to a short kind string.

## Control flow
Wrapper macros call the underlying syscall and report failures through `error_at_line()` plus `CHECK_FAIL()`. `create_pair()` creates a listening socket, creates/binds a client, connects, and then completes datagram, stream, or seqpacket pairing with type-specific logic. Cleanup is helped by `__close_fd` and `take_fd()` so ownership moves cleanly to output parameters.

## Dependencies
The header depends on Unix sockets, vsock UAPI, `select()`, `getsockopt()`, `SOMAXCONN`, and the selftest failure macros from including translation units. Some helpers depend on `libbpf_strerror()` for libbpf error reporting.

## Integration points
It is included by sockmap helper/test files and provides the common socket setup surface used by tests that need reliable local connected sockets across address families.

## Risks
Because many helpers assert on failure, callers may continue with negative FDs if they ignore return values after a reported failure. Vsock support may be absent on some kernels. Timeout values are fixed at 30 seconds, which can make environmental stalls expensive.

## Test/build signals
The header has no standalone test entry. Build signals are successful inclusion in C tests; runtime signals are the absence of `FAIL*` reports from wrappers and successful connected socket creation for requested families and types.
