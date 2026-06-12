# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tcp_rtt.c

## Purpose
This file tests a sockops BPF program that reads TCP RTT-related socket fields and stores them in socket local storage. It verifies expected counters after connection establishment and after one payload byte is acknowledged.

## Important APIs/data structures
`struct tcp_rtt_storage` mirrors the socket storage values read back from the BPF map: invocation count, DSACK duplicate count, delivered counters, retransmit count, and nonzero RTT values. The test uses `tcp_rtt.skel.h`, `socket_storage_map`, the `_sockops` program, `BPF_CGROUP_SOCK_OPS`, and TCP `TCP_INFO` through `getsockopt()`.

## Control flow
`test_tcp_rtt()` joins cgroup `/tcp_rtt`, starts an IPv4 TCP server, and calls `run_test()`. `run_test()` loads the skeleton, attaches the sockops program to the cgroup, connects a client, verifies storage after SYN-ACK with `invoked == 1` and `delivered == 1`, sends one byte, waits for the ACK by polling `tcpi_unacked`, and verifies storage again with `invoked == 2` and `delivered == 2`. Cleanup closes the client, destroys the skeleton, and closes server/cgroup fds.

## Dependencies
The file depends on cgroup helpers, network helpers, TCP socket support, `TCP_INFO`, socket local storage map support, and generated `tcp_rtt.skel.h`.

## Integration points
It connects cgroup sockops callbacks, socket storage, user-space TCP traffic, and kernel TCP accounting fields. The map lookup key is the client socket fd, so the user-space socket remains the handle for verifying BPF-populated state.

## Risks
The ACK wait loop uses a short retry sleep and can be timing-sensitive on slow systems. The test only asserts RTT fields are nonzero, not exact, acknowledging kernel timing variability. It does not explicitly detach the cgroup program before skeleton destruction, relying on libbpf cleanup.

## Test/build signals
Passing requires cgroup join, server start, skeleton load, sockops attach, successful client connection, map lookup success, expected counter values, nonzero RTT fields, and ACK observation. Build requires the generated RTT skeleton.
