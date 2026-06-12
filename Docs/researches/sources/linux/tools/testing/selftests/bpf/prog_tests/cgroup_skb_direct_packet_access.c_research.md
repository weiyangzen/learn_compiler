# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_skb_direct_packet_access.c

## Purpose
Tests direct packet access support for cgroup skb programs through `bpf_prog_test_run` on a skeleton program.

## Important APIs/data structures
Uses `cgroup_skb_direct_packet_access.skel.h`, skeleton open/load/destroy APIs, `bpf_prog_test_run_opts`, a 64-byte zeroed packet buffer, the skeleton program file descriptor, and BSS field `data_end`.

## Control flow
`test_cgroup_skb_prog_run_direct_packet_access()` loads the skeleton, runs `direct_packet_access` with the packet buffer through `bpf_prog_test_run_opts`, asserts retval is `1`, and checks the BPF program recorded a nonzero `data_end`.

## Dependencies
Depends on generated skeleton and kernel support for test-running cgroup skb programs with direct packet access.

## Integration points
Validates verifier and test-run behavior for packet pointers in cgroup skb program type.

## Risks
The source is intentionally small, so most logic is in the BPF-side skeleton program. Kernel support for cgroup skb direct packet access determines whether this passes.

## Test/build signals
Pass signals are successful skeleton load, zero error from `bpf_prog_test_run_opts`, retval `1`, and nonzero `skel->bss->data_end`.
