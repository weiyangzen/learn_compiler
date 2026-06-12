# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tcpbpf_user.c

## Purpose
This file runs a cgroup sockops test that exercises TCP callback events, socket option access, and byte/counter accounting. It drives a loopback IPv6 TCP connection and verifies the BPF program's global result structure.

## Important APIs/data structures
`struct tcpbpf_globals` comes from `test_tcpbpf.h` and is exposed through the generated `test_tcpbpf_kern` skeleton BSS as `global`. `verify_result()` checks event bits for sockops callbacks, data/ack counters, callback return-value checks, listen/close counts, and TCP `SAVE_SYN`, `SAVED_SYN`, and `window_clamp` observations. Attachment uses `bpf_program__attach_cgroup()` on `/tcpbpf-user-test`.

## Control flow
`test_tcpbpf_user()` loads the skeleton, joins a cgroup, attaches `bpf_testcb`, and calls `run_test()`. `run_test()` starts an IPv6 loopback server, connects a client, accepts the connection, sends 1000 bytes client-to-server and 500 bytes server-to-client, then shuts down the accepted side first to produce deterministic byte/ack ordering. If the socket workflow succeeds, it calls `verify_result()` on the BPF global data.

## Dependencies
The test depends on cgroup sockops support, IPv6 loopback, `network_helpers.h`, `test_tcpbpf.h`, and the generated kernel skeleton. It uses standard socket send/recv/shutdown semantics.

## Integration points
It integrates the BPF sockops program with the selftest cgroup, socket helper-created TCP connections, and BSS result verification. The expected event bitmask ties user-space traffic to specific kernel sockops callbacks.

## Risks
The expected counters are precise and depend on the connection shutdown order and BPF program behavior. Network stack changes that add or reorder callbacks can break the event-map expectation. The test assumes cgroup attach succeeds and does not run in a fresh network namespace.

## Test/build signals
Passing requires skeleton load, cgroup join, cgroup attach link, successful send/receive/shutdown sequence, and exact global counter/option assertions. Build requires `test_tcpbpf_kern.skel.h`.
