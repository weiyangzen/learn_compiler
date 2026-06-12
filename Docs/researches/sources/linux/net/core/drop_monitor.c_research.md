# Research: sources/linux/net/core/drop_monitor.c

## Purpose
`drop_monitor.c` implements the NET_DM generic netlink service for monitoring dropped packets. It can report software drops from `kfree_skb` and NAPI polling, hardware drops from devlink trap reports, and expose either summary counts or cloned packet reports with metadata.

## Important APIs/data structures
- Global state includes `trace_state`, `monitor_hw`, `net_dm_mutex`, `dm_hit_limit`, `dm_delay`, `dm_hw_check_delta`, `net_dm_alert_mode`, `net_dm_trunc_len`, and `net_dm_queue_len`.
- `struct per_cpu_dm_data` holds a raw spinlock, either an alert skb or hardware summary entries, a packet drop queue, work item, timer, and per-CPU dropped-report stats.
- `struct net_dm_alert_ops` selects summary versus packet-mode probe/work functions.
- `struct net_dm_skb_cb` stores drop reason plus either software PC or copied devlink hardware metadata in skb control buffer.
- Generic netlink family `net_drop_monitor_family` exposes config, start, stop, config-get, and stats-get commands.

## Control flow
Software summary mode registers tracepoints for `kfree_skb` and `napi_poll`; drops are aggregated per CPU by program counter into a preallocated netlink message and sent after a delay timer fires. Software packet mode clones dropped skbs, records timestamp/reason/location, queues them per CPU with a length limit, and workqueue context emits `NET_DM_CMD_PACKET_ALERT` messages.

Hardware summary mode registers the devlink trap report tracepoint, filters out control traps, aggregates trap-name counts per CPU, and emits summary alerts. Hardware packet mode clones trapped skbs, deep-copies devlink trap metadata and optional flow-action cookie, queues packets, and emits packet alerts with hardware origin fields.

Generic netlink config commands are serialized by `net_dm_mutex`. Monitoring start takes a module reference, initializes per-CPU work/timers/buffers, and registers tracepoints. Stop unregisters tracepoints, synchronizes tracepoint callbacks, deletes timers, cancels work, drains queues, and drops the module reference.

## Dependencies
The file depends on netdevice, skbuff, generic netlink, netevent, devlink, dropreason, tracepoints for skb/NAPI/devlink, timers, workqueues, per-CPU data, u64 stats, and module infrastructure. Hardware monitoring depends on `CONFIG_NET_DEVLINK`.

## Integration points
It exposes the `NET_DM` generic netlink family and multicast group, hooks into software tracepoints and devlink hardware trap tracepoints, and registers a netdevice notifier that allocates `dev->dm_private` state for NAPI rx_dropped polling. Userspace receives summary or packet reports through the generic netlink multicast family.

## Risks
Tracepoint callbacks run in constrained contexts, so allocation uses atomic GFP where needed and packet cloning must be bounded by `net_dm_queue_len`. Packet mode can drop reports when queues are full, tracked in stats. Metadata copies hold netdev references and must be freed on all queue drain/error paths. Configuration is blocked while monitoring is active to avoid changing alert mode under registered tracepoints. Program-counter storage is rejected on architectures with pointers larger than 8 bytes.

## Test/build signals
The file is a module with `module_init(init_net_drop_monitor)` and `module_exit(exit_net_drop_monitor)`, GPL v2 metadata, and `MODULE_ALIAS_GENL_FAMILY("NET_DM")`. Init registers a netdevice notifier and generic netlink family, warning if multicast group offset differs from `NET_DM_GRP_ALERT`. There is no local KUnit suite.
