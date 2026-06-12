# Research: sources/linux/net/core/sysctl_net_core.c

## Purpose

`sysctl_net_core.c` registers `/proc/sys/net/core` controls for global and per-network-namespace networking core tunables. It provides custom handlers for CPU masks, RPS/RFS flow tables, flow-limit allocation, default qdisc, device weight recalculation, RSS key display, skb defer static-key toggling, and restricted BPF JIT settings.

## Important APIs/Data Structures

The main tables are `net_core_table` for init-net/global controls and `netns_core_table` for per-net controls. Tunables include `mem_pcpu_rsv`, `dev_weight`, `netdev_max_backlog`, `qdisc_max_burst`, `netdev_rss_key`, BPF JIT knobs, timestamp prequeue, ratelimit message cost/burst, RPS/RFS and flow-limit settings, busy poll settings, `default_qdisc`, budgets, skb fragment limits, fallback tunnel behavior, GRO batch size, unregister timeout, `skb_defer_max`, `somaxconn`, `optmem_max`, `txrehash`, `txq_reselection_ms`, `tstamp_allow_data`, `bypass_prot_mem`, and socket buffer defaults/limits.

Exported globals include `sysctl_fb_tunnels_only_for_init_net` and `sysctl_devconf_inherit_init_net`.

## Control Flow

Initialization uses `fs_initcall(sysctl_core_init)`. It registers the global `net_core_table` under init_net and then registers pernet operations. For each network namespace, `sysctl_core_net_init` either reuses `netns_core_table` for init_net or duplicates it for non-init namespaces, rewrites data pointers from `init_net` to the target `struct net`, and makes socket buffer limit/default entries read-only in non-init namespaces. Exit unregisters the table, frees per-net RPS mask state, and frees duplicated table storage.

Custom handlers process writes atomically around local mutexes. RPS default mask parsing allocates per-net cpumasks and validates housekeeping CPUs. RPS socket flow sizing rounds to powers of two, swaps global flow-table pointers with release ordering, and toggles static branches. Flow-limit CPU writes allocate or remove per-CPU flow-limit tables under RCU. Device weight writes recompute RX/TX weights. `proc_do_skb_defer_max` toggles `skb_defer_disable_key` when the effective zero/nonzero state changes.

## Dependencies

The file depends on sysctl, netdevice, RPS/RFS, busy poll, qdisc, net hotdata, protocol memory, CPU isolation, ratelimit, BPF JIT globals, and pernet registration. Many sections are guarded by `CONFIG_RPS`, `CONFIG_NET_FLOW_LIMIT`, `CONFIG_NET_SCHED`, `CONFIG_BPF_JIT`, `CONFIG_HAVE_EBPF_JIT`, and `CONFIG_NET_RX_BUSY_POLL`.

## Integration Points

`sock.c` consumes socket buffer and optmem sysctls, high-order allocation static key state, and per-net core options. Receive-path code consumes RPS/RFS and flow-limit tables. Queueing code consumes default qdisc and qdisc burst settings. BPF JIT sysctls gate BPF behavior. The boot parameter parser for `fb_tunnels=` writes the fallback tunnel policy before sysctl registration.

## Risks

Risks include per-net pointer rewriting mistakes, non-init namespace mutability leaks, RCU lifetime bugs for flow tables, partial failure during flow-limit writes, and privilege mistakes around BPF JIT controls. Several handlers intentionally do not unwind all previous changes on allocation failure, so callers must tolerate partial flow-limit state. Static key toggles must stay synchronized with the actual tunable value.

## Test/Build Signals

Build signals are dominated by config-guarded table entries and handlers. Runtime signals include sysctl registration in init and non-init namespaces, read-only socket buffer knobs outside init_net, valid cpumask formatting with newline output, rejection of non-power-of-two flow-limit table lengths, `CAP_SYS_ADMIN` enforcement for restricted BPF JIT writes, and correct cleanup during namespace teardown.
