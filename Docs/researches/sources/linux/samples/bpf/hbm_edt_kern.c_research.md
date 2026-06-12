# Research: sources/linux/samples/bpf/hbm_edt_kern.c

## Purpose
Implements the EDT-based HBM cgroup egress BPF program that schedules packet timestamps and uses time-based thresholds for marking or dropping.

## Important APIs/Data Structures
Entry point `_hbm_out_cg` is in `SEC("cgroup_skb/egress")`. It uses `struct hbm_pkt_info`, `struct hbm_vqueue`, `struct hbm_queue_stats`, `queue_state`, `queue_stats`, and constants from `hbm_kern.h`.

## Control Flow
The program reads policy stats, optionally skips loopback, extracts packet info, obtains cgroup local storage, initializes EDT queue state, updates `lasttime` under `bpf_spin_lock`, sets `skb->tstamp` to the send time, refreshes rate from `queue_stats`, decides drop/congestion/CWR flags from time debt thresholds, updates stats, rolls back lasttime for drops, and returns allow/drop with optional CWR bit.

## Dependencies
Depends on cgroup skb egress hooks, BPF local storage, spin locks, skb timestamp support, ECN helper, random helper, TCP socket inspection helpers from `hbm_kern.h`, and userspace policy updates by `hbm.c`.

## Integration Points
Selected by `hbm.c --edt` and by `do_hbm_test.sh --edt`; expected to run with fq qdisc for Earliest Departure Time behavior.

## Risks
EDT behavior depends on qdisc support and interpretation of `skb->tstamp`. Time threshold tuning is fixed and may not fit all links. Dropping after updating virtual send time requires precise rollback.

## Test/Build Signals
Compilation to `hbm_edt_kern.o` and successful cgroup attach are basic signals. Runtime should show rate limiting with fq/EDT and optional stats reflecting marked, dropped, CWR, and ECN packets.
