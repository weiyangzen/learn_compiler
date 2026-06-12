# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_ancestor.c

## Purpose
Tests cgroup ancestor ID reporting from a TC egress BPF program on IPv6 UDP traffic.

## Important APIs/data structures
Uses `cgroup_ancestor.skel.h`, `struct test_data`, `bpf_tc_hook`, `bpf_tc_opts`, netns token helpers, and skeleton BSS fields `dport` and `cgroup_ids`.

## Control flow
The test loads the skeleton, joins a cgroup, creates a network namespace, brings loopback up, attaches the BPF program to TC egress on loopback, sends an IPv6 datagram to the configured port, and compares recorded ancestor IDs for root, current parent, target cgroup, and a nonexistent level.

## Dependencies
Depends on cgroup helpers, network namespace commands, TC BPF attach support, IPv6 loopback, and `inet_pton`/socket syscalls.

## Integration points
Connects cgroup hierarchy helper behavior to packet-processing BPF execution through TC.

## Risks
Failures can stem from namespace setup, loopback interface lookup, qdisc attach, cgroup ID assumptions, or UDP send failure before BPF runs.

## Test/build signals
Pass signals are successful skeleton load, cgroup join, TC attach, datagram send, and exact equality for all expected ancestor ID slots.
