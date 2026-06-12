# Research: sources/linux/samples/bpf/hbm_out_kern.c

## Purpose
Implements the credit-based HBM cgroup egress BPF program for rate limiting and congestion notification.

## Important APIs/Data Structures
Entry point `_hbm_out_cg` uses `struct hbm_vqueue` cgroup storage, shared `queue_stats`, `struct hbm_pkt_info`, credit thresholds from `hbm_kern.h`, and return bits `ALLOW_PKT`, `DROP_PKT`, and `CWR`.

## Control Flow
For each skb, the program reads policy, skips loopback unless configured, extracts packet/TCP info, initializes local queue state, updates credit under spin lock based on elapsed time and packet length, refreshes rate, decides congestion/drop/CWR behavior based on negative credit, attempts ECN CE marking, updates stats, restores credit on drops, and returns the action.

## Dependencies
Depends on cgroup skb egress BPF, BPF spin locks, map/local storage helpers, ECN helper, random helper, and shared `hbm_kern.h`.

## Integration Points
Default BPF program loaded by `hbm.c` and used by `do_hbm_test.sh`. Userspace updates rate and flags through `queue_stats`.

## Risks
Credit thresholds and `MAX_CREDIT` are fixed. Rate changes are sampled from the map per packet. Non-TCP congestion policy can drop traffic, and loopback bypass depends on `skb->ifindex == 1`.

## Test/Build Signals
Successful build produces `hbm_out_kern.o`. Functional signals are cgroup attach success, throughput near configured `-r` rate, and stats showing packet/byte totals plus mark/drop/CWR distributions.
