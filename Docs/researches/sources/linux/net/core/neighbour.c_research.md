# Research: sources/linux/net/core/neighbour.c

## Purpose

`neighbour.c` implements the generic neighbor cache used by ARP/IPv4 and NDISC/IPv6 style address resolution. It manages neighbor entries, proxy neighbor entries, neighbor parameters, garbage collection, reachability state transitions, packet queuing during resolution, rtnetlink operations, proc statistics, sysctl tables, and notification/tracing hooks.

## Important APIs/Data Structures

- `struct neigh_table` represents a protocol neighbor table, including hash buckets, proxy hash buckets, default parameters, per-CPU statistics, GC thresholds, work items, and proxy queues.
- `struct neighbour` represents one resolved or resolving network-layer-to-link-layer mapping, with NUD state, hardware address, timers, queued skbs, output method, flags, and references.
- `struct pneigh_entry` represents proxy neighbor entries.
- `struct neigh_parms` stores tunable timing/probe/queue parameters, optionally per device.
- Exported APIs include `neigh_lookup()`, `__neigh_create()`, `neigh_update()`, `neigh_event_ns()`, `neigh_resolve_output()`, `neigh_connected_output()`, `neigh_direct_output()`, `pneigh_enqueue()`, `neigh_parms_alloc()`, `neigh_parms_release()`, `neigh_table_init()`, `neigh_table_clear()`, `neigh_for_each()`, `__neigh_for_each_release()`, `neigh_xmit()`, proc helpers, and sysctl register/unregister helpers.
- Netlink policies include `nda_policy`, neighbor table policies, and neighbor table parameter policies.

## Control Flow

Neighbor lookup runs under RCU and takes a reference if a matching entry is found. Creation allocates an entry, initializes locks/timers/queues/parameters, runs protocol/device setup callbacks, grows the hash table when needed, checks for an existing duplicate under the table lock, then publishes the entry through RCU hash lists and the device neighbor list.

Resolution begins through `__neigh_event_send()` or transmit helpers. If a neighbor is incomplete or stale, the code queues skbs up to byte limits, starts timers, sends probes through `ops->solicit`, and eventually processes queued packets when `__neigh_update()` makes the entry valid. Connected entries switch to fast output; suspicious/stale entries switch back to the slower output path.

`neigh_timer_handler()` drives NUD transitions among reachable, delay, probe, stale, failed, and incomplete states. It sends notifications and netevent callbacks on relevant state changes, invalidates failed queues, and reschedules probes while limits remain.

Garbage collection uses forced GC on allocation pressure and periodic delayed work to remove failed or stale unreferenced entries. Managed neighbors are periodically reprobed. Proxy neighbor entries use a small hash table plus a delayed proxy queue processed by `neigh_proxy_process()`.

Rtnetlink handlers implement add, delete, get, dump, table dump, and table parameter set operations for `RTM_*NEIGH` and `RTM_*NEIGHTBL`. Sysctl registration builds per-family/per-device `net/<family>/neigh/<name>` tables for tunables.

## Dependencies

The file depends on netdevice, dst, ARP, IPv6 addrconf, sockets, rtnetlink, netlink attributes, procfs, sysctl, timers, workqueues, RCU, random numbers, per-CPU statistics, skb queues, netevent notifiers, and neighbor tracepoints. Protocol-specific behavior is injected through `struct neigh_table` callbacks and neighbor operations.

## Integration Points

ARP and NDISC register their tables through `neigh_table_init()` and use the generic lookup/update/output machinery. Device drivers can participate through neighbor construct/destroy/setup callbacks and hard-header operations. User space manages entries through rtnetlink and tunables through sysctl. Procfs exposes per-table stats and table iteration helpers are exported for protocol proc files. Tracepoints and netevent notifiers publish neighbor state changes to observability and dependent subsystems.

## Risks

Locking is delicate: table hash updates require `tbl->lock`, per-entry state requires `neigh->lock`, hardware-address reads use `ha_lock`, proxy entries use `phash_lock`, and many readers depend on RCU. Calling complex callbacks while holding the wrong lock can deadlock. GC thresholds and exemption flags determine whether entries can be reclaimed; incorrect flag handling can leak entries or delete externally managed mappings. Netlink validation protects ABI and state invariants such as externally validated entries requiring valid states. Timer, queue, and reference-count ordering is critical during deletion.

## Test/Build Signals

Build coverage should include procfs and sysctl enabled/disabled, IPv4 and IPv6 neighbor users, and rtnetlink support. Runtime signals include successful ARP/ND resolution, neighbor add/delete/get/dump via rtnetlink, sysctl tunable updates under `net/ipv4/neigh` and `net/ipv6/neigh`, proc stats updates, GC under table pressure, tracepoint emission for neighbor updates/timers, and no leakage warnings when tables are cleared.
