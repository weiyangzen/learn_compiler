# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kfree_skb.c

## Purpose
Serially tests raw tracepoint and fentry/fexit handling around `kfree_skb`/`eth_type_trans`, validating skb metadata and packet bytes delivered through a perf buffer.

## Important APIs/Data Structures
Uses `kfree_skb.skel.h`, `test_pkt_access.bpf.o`, `struct __sk_buff`, control buffer fixture `cb`, perf-buffer callback `on_sample()`, raw tracepoint attach, fentry/fexit trace attach, and BSS map lookup for boolean results.

## Control Flow
The test loads a sched-cls packet program, loads/attaches the kfree skeleton probes, creates a perf buffer, copies control-buffer data into the skb context, runs the packet program on `pkt_v6`, polls the perf buffer, validates callback-observed metadata and packet headers, then reads skeleton BSS results.

## Dependencies
Requires raw tracepoint, fentry/fexit tracing, perf buffers, IPv6 packet fixture, and the packet-access BPF object. It is serial due to a noted parallel-mode kernel panic risk.

## Integration Points
Combines packet test-run, skb control-buffer propagation, trace hooks, and perf-buffer sample validation.

## Risks
Spurious `kfree_skb` events are filtered by loopback ifindex but can still affect timing. Parallel execution is explicitly avoided.

## Test/Build Signals
Passing signals include successful attaches, successful IPv6 packet test-run, perf-buffer callback setting `passed`, and both BSS test flags true.
