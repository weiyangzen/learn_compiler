# Research: sources/linux/include/net/neighbour.h

## Purpose
This header defines the generic neighbour-cache subsystem used by ARP, IPv6 ND, and related L2 resolution users. It includes neighbour entries, parameter tables, proxy entries, hash tables, output helpers, sysctl/seq hooks, and reference-management helpers.

## Important APIs and Data Structures
Core structures are `neigh_parms` for per-device/default tunables, `neigh_statistics`, `struct neighbour` for cached link-layer resolution state, `struct neigh_ops` for protocol-specific solicit/error/output operations, `struct pneigh_entry` for proxy entries, `struct neigh_hash_table`, and `struct neigh_table`. APIs initialize/clear tables, look up/create/update/destroy neighbours, send events/probes, handle device down/carrier/address changes, manage proxy entries, iterate and expose seq/sysctl state, transmit through neighbour resolution, and manipulate references.

## Control Flow
Protocol code initializes a `neigh_table`, allocates per-device params, and uses lookup/create APIs on packet output. If an entry is connected and has an hh cache, `neigh_output()` can prepend cached headers directly; otherwise it calls the protocol output operation, which may queue the skb and solicit resolution through `neigh_event_send()`. Timers, GC lists, managed lists, and proxy queues maintain state over time.

## Dependencies
It depends on netdevice, sk_buff, RCU, refcount, timers, workqueues, rtnetlink, sysctl, seq_file, neighbour UAPI flags, and optional bridge netfilter header-cache behavior.

## Integration Points
The neighbour table is used by IPv4 ARP, IPv6 ND, MPLS or other L3/L2 resolution code, route output paths, sysctl/proc/net reporting, rtnetlink neighbour messages, and netevent notifications.

## Risks
Concurrency is the main risk: entries combine RCU hash lookup, refcounts, rwlocks, seqlocks for hardware address snapshots, timers, and per-table locks. Output paths must not use stale hh cache data or underflow skb headroom. Parameter update macros distinguish initialization from runtime writes and must preserve data-state bits.

## Test and Build Signals
Build signals are broad networking builds. Runtime signals include neighbour lookup hit/miss stats, ARP/ND resolution, queued skb release after resolution, GC behavior under thresholds, sysctl/proc output, device-down cleanup, and no refcount/RCU warnings.
