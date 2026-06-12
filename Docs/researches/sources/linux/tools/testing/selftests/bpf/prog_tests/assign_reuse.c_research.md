# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/assign_reuse.c

## Purpose

`assign_reuse.c` tests interaction between TC socket assignment, reuseport selection programs, and socket maps. It verifies that traffic is first dropped by a reuseport program and later accepted after replacing the reuseport program, while preserving expected socket cookie observations.

## Important APIs and Data Structures

Key helpers include `attach_reuseport()`, `cookie()`, `echo_test_udp()`, `echo_test_tcp()`, and `run_assign_reuse()`. The test uses `assign_reuse.skel.h`, `bpf_tc_hook`, `bpf_tc_opts`, a reuseport server set from `start_reuseport_server()`, and a socket map updated with the server fd.

## Control flow

`test_assign_reuse()` creates a network namespace, brings loopback up, enters it, and runs TCP/UDP IPv4/IPv6 subtests. `run_assign_reuse()` loads the skeleton, starts a reuseport server, attaches the drop reuseport program, inserts the server socket into the BPF map, attaches the TC program on loopback, verifies traffic is dropped, swaps to the accept reuseport program, verifies echo traffic succeeds, checks cookie and execution counters, then detaches and cleans up.

## Dependencies

The file depends on network namespace tooling, `network_helpers.h`, libbpf TC APIs, socket map operations, reuseport BPF attachment through `SO_ATTACH_REUSEPORT_EBPF`, and `test_progs.h`. It also uses shell-style `SYS()` helper calls for namespace setup and cleanup.

## Integration points

This prog test ties together cgroup-independent networking helpers, TC ingress/egress infrastructure, reuseport BPF programs, and BPF socket maps. It is a regression test for assigning packets to sockets and then allowing reuseport logic to accept or reject them.

## Risks

The test requires privileges to create namespaces, configure loopback, attach TC programs, and attach reuseport BPF. UDP and TCP have different observable drop errors (`EAGAIN` versus `ECONNREFUSED`). Cleanup must detach TC hooks and remove the namespace to avoid polluting later tests.

## Test and Build Signals

Passing signals are successful namespace setup, skeleton load, reuseport attachment, socket map update, TC hook attach, expected drop/accept behavior for all four protocol/family combinations, and matching server socket cookie in BSS.
