# Research: sources/linux/net/core/hotdata.c

## Purpose
`hotdata.c` defines cache-aligned global networking tunables and hot-path lists used across the network core. It centralizes default values for GRO, NAPI budget, backlog, qdisc burst, device weights, skb fragment limits, deferred skb freeing, and per-CPU memory reserves.

## Important APIs/Data Structures
The primary exported object is `struct net_hotdata net_hotdata __cacheline_aligned`. It initializes `offload_base`, `gro_normal_batch`, `netdev_budget`, `netdev_budget_usecs`, `tstamp_prequeue`, `max_backlog`, `qdisc_max_burst`, `dev_tx_weight`, `dev_rx_weight`, `sysctl_max_skb_frags`, `sysctl_skb_defer_max`, and `sysctl_mem_pcpu_rsv`.

The file also defines `struct net_aligned_data net_aligned_data`, a global aligned-data object declared but not explicitly initialized here.

## Control Flow
There is no procedural control flow beyond static initialization. The `offload_base` list head is initialized with `LIST_HEAD_INIT`, and all scalar defaults are set at compile/link time.

## Dependencies
The file depends on cache alignment, list initialization, jiffies-derived timing constants, IP/skbuff fragment constants, protocol memory reserve constants, and declarations from `net/hotdata.h` and `net/aligned_data.h`.

## Integration Points
`gro.c` and `gso.c` read `net_hotdata.offload_base` for protocol offload handlers. `gro_cells.c` uses `net_hotdata.max_backlog` to drop overfull cell queues. Receive, transmit, qdisc, backlog, sysctl, and deferred-free code elsewhere in the network core consume the initialized tunables.

## Risks
This file is deceptively small but high-impact: changing defaults can affect global packet processing behavior, latency, CPU consumption, and memory use. Because `net_hotdata` is exported and cacheline-aligned for hot-path access, adding fields or changing layout can affect cache locality. The defaults must remain coherent with sysctl bounds and users that assume nonzero budgets.

## Test/Build Signals
The main build signal is `EXPORT_SYMBOL(net_hotdata)`, which lets many network objects link against the global. Runtime validation is indirect: packet receive throughput, GRO batching, backlog behavior, qdisc burst behavior, and sysctl-visible defaults should be checked after changes. There are no local functions or selftests in this file.
