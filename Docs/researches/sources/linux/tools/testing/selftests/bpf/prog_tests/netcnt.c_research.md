# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/netcnt.c

## Purpose
Tests cgroup network byte/packet accounting using global and per-CPU BPF cgroup storage. It verifies no packet loss across global plus per-CPU cached counters.

## Important APIs/data structures
Uses `netcnt_prog.skel.h`, `netcnt_common.h`, `union net_cnt`, `union percpu_net_cnt`, `struct bpf_cgroup_storage_key`, and `MAX_PERCPU_PACKETS`.

## Control flow
The serial test loads the skeleton, allocates a per-CPU counter buffer, joins `/netcnt`, attaches the egress cgroup program, runs IPv6 ping to `::1` for 10,000 packets, gets the cgroup storage key, reads global and per-CPU maps, folds per-CPU counters into totals, and checks packet and byte thresholds.

## Dependencies
Requires cgroup storage support, IPv6 ping command, local loopback networking, possible CPU count, and generated skeleton.

## Integration points
Covers BPF cgroup storage accounting and per-CPU batching behavior under real packet traffic.

## Risks
Some packets may remain in per-CPU cache, which is why per-CPU entries are bounded by `MAX_PERCPU_PACKETS` and folded into totals. The test is serial due to cgroup and traffic side effects.

## Test/build signals
Passing signals are each per-CPU packet count within the maximum, combined packet count at least 10,000, and bytes at least packets times 104.
