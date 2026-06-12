# Research: sources/linux/include/net/ip_vs.h

## Purpose
This header defines the IP Virtual Server kernel API: protocol parsing, connection and service state, real-server destinations, schedulers, persistence engines, app helpers, per-net namespace state, resizable hash tables, statistics, sync daemon configuration, transmitters, and netfilter/conntrack integration.

## Important APIs and Data Structures
- `struct ip_vs_iphdr` normalizes IPv4/IPv6 packet metadata for IPVS, including header offset, L4 offset, fragment offset, protocol, flags, and addresses.
- `struct ip_vs_conn`, `struct ip_vs_conn_param`, and `struct ip_vs_conn_hnode` model scheduled connections, lookup keys, bidirectional hash nodes, sequence deltas, timers, destination binding, and packet transmitter selection.
- `struct ip_vs_service`, `struct ip_vs_dest`, `struct ip_vs_scheduler`, `struct ip_vs_pe`, and `struct ip_vs_app` define virtual services, real servers, scheduling plugins, persistence engines, and protocol application helpers.
- `struct netns_ipvs` stores namespace-local tables, counters, sysctls, estimator state, sync state, protocol/app registries, service resize state, and hooks.
- `struct ip_vs_rht` and walk macros implement RCU/seqcount-aware resizable hash tables for services and connections.
- APIs cover protocol registration, connection lookup/create/expire, scheduler binding, service/destination lookup, app and persistence registration, sync daemon control, estimator control, transmit methods, conntrack integration, and hook registration.

## Control Flow
Packet handling fills `ip_vs_iphdr`, locates protocol data, looks up or schedules a connection, optionally binds app/persistence state, and calls the connection's selected packet transmitter. Services hold destinations and scheduler state. Connections transition protocol-specific state, update counters, may synchronize to backup daemons, and expire through timers. Hash tables may resize while readers walk old and new tables under RCU and seqcount retry loops.

## Dependencies
The header depends on IPVS UAPI, lists, RCU hash lists, spinlocks, atomics/refcounts, workqueues, timers, netfilter address types, IPv4/IPv6 headers, IPv6 helpers, optional conntrack, net namespaces, CPU isolation housekeeping, and siphash.

## Integration Points
It integrates with netfilter hooks, conntrack, protocol modules for TCP/UDP/SCTP/ICMP/AH/ESP, scheduler modules, persistence modules, app helpers such as FTP, service control via netlink/ioctl, statistics estimators, sync daemons, and IPv4/IPv6 transmit paths.

## Risks
Concurrency is complex: RCU, refcounts, spinlocks, rwsems, delayed work, seqcounts, and timers all guard different parts of IPVS state. Hash-table resizing can expose duplicates to some walkers. Conntrack ownership must be released or replaced carefully. IPv6 support is conditional, and mixed address-family destinations are tracked because sync mode has limitations. Sysctl and estimator behavior diverge when `CONFIG_SYSCTL` is absent.

## Test and Build Signals
Build coverage should include `CONFIG_IP_VS_IPV6`, protocol modules, `CONFIG_SYSCTL`, and optional conntrack. Runtime signals include service/destination add/delete, scheduler registration and scheduling, connection lookup in both directions, NAT/tunnel/direct-route transmitters, estimator start/stop, sync master/backup start, table resizing, and conntrack update/confirm paths.
