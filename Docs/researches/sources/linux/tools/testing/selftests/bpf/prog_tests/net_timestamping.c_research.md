# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/net_timestamping.c

## Purpose
Tests BPF socket timestamping hooks and their interaction with normal socket timestamping error-queue delivery for IPv4 and IPv6 TCP.

## Important APIs/data structures
Uses `net_timestamping.skel.h`, cgroup attach for `skops_sockopt`, `SO_TIMESTAMPING`, `SCM_TIMESTAMPING`, `MSG_ERRQUEUE`, `sock_extended_err`, and BSS counters `nr_active`, `nr_snd`, `nr_sched`, `nr_txsw`, and `nr_ack`.

## Control flow
Each subtest joins a cgroup, creates a fresh netns, loads and attaches the skeleton and cgroup program, starts a loopback TCP server, connects a client, optionally enables socket timestamping, records user time, writes a 30-byte payload, and optionally drains the error queue to validate schedule/send/ack timestamps. It then checks BPF-side counters.

## Dependencies
Requires socket timestamping support, cgroup sockops/sockopt attach support, netns helpers, local TCP, and generated skeleton.

## Integration points
Bridges BPF timestamping callbacks with Linux socket timestamping control messages and error queue semantics.

## Risks
Timestamp validation allows a 10 second tolerance but still depends on clock behavior and timely error-queue delivery. Static counters are reset after each timestamping validation.

## Test/build signals
Passing signals include one active socket, two send events, one sched event, one tx software event, one ack event, and, when enabled, one of each socket timestamping control message in order.
