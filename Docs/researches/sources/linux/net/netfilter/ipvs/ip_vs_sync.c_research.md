# Research: sources/linux/net/netfilter/ipvs/ip_vs_sync.c

## Purpose

`ip_vs_sync.c` implements IPVS connection synchronization between master and backup load balancers over multicast UDP. It serializes IPVS connection state into version 0 or version 1 sync messages, sends them from master kernel threads, receives them on backup threads, and recreates or updates backup connection table entries.

## Important APIs/Data Structures

- Versioned wire formats include `struct ip_vs_sync_conn_v0`, `struct ip_vs_sync_v4`, `struct ip_vs_sync_v6`, `struct ip_vs_sync_mesg_v0`, and `struct ip_vs_sync_mesg`.
- `struct ip_vs_sync_buff` owns an outgoing message buffer and queue linkage.
- `struct ip_vs_sync_thread_data` holds per-thread task, socket, buffer, namespace, and id.
- `ip_vs_sync_conn()` serializes a connection and its control chain; `ip_vs_sync_conn_v0()` handles the legacy IPv4 format.
- `ip_vs_process_message()` decodes received messages; `ip_vs_proc_conn()` creates or updates backup connections.
- `start_sync_thread()` and `stop_sync_thread()` manage master and backup daemon threads.
- `ip_vs_sync_net_init()` and `ip_vs_sync_net_cleanup()` initialize and tear down per-netns sync state.

## Control Flow

On the master side, `ip_vs_sync_conn()` first checks whether a connection should be synced based on state, packet thresholds, refresh period, retries, template/persistence mode, and one-packet flags. It selects a master thread, gets or allocates a sync buffer, appends a v1 connection record with IPv4 or IPv6 addresses, flags, state, ports, fwmark, timeout, optional sequence data, and optional persistence-engine data/name. Buffers are queued when full or aged, then master threads send them asynchronously over multicast sockets.

On the backup side, receive threads wait for datagrams, validate message size and sync id, distinguish v1 from v0, validate record sizes and option lengths, resolve protocol and optional persistence engine, and call `ip_vs_proc_conn()`. That function looks up existing connections/templates, handles replacement or inactive expiration messages, updates flags and counters, binds destinations when possible, sets sequence options, state, old state, packet threshold, and timeout.

Thread startup prepares multicast defaults, validates the interface, sizes messages by MTU and header length, creates per-port sockets, allocates master queues or backup receive buffers, and starts one thread per sync port. Shutdown clears sync state, stops threads, drains queued buffers, releases sockets, and decrements the IPVS use count.

## Dependencies

- Uses kernel sockets, multicast group join APIs, kthreads, wait queues, delayed work, RTNL locking, net devices, timers/jiffies, atomics, and unaligned endian helpers.
- Depends heavily on IPVS connection table APIs, destination lookup, persistence engine lookup, protocol lookup, sysctls, and per-netns sync configuration.
- Supports IPv6 conditionally through `CONFIG_IP_VS_IPV6`.

## Integration Points

- IPVS packet and connection paths call `ip_vs_sync_conn()` when master sync is active.
- Backup sync can allocate the connection table even before services are enabled so it can receive synchronized entries.
- Persistence engines participate through PE name/data options, and protocol handlers provide state bounds and timeout tables.
- Sync daemons are controlled through IPVS control-plane configuration using `struct ipvs_sync_daemon_cfg`.

## Risks

- Wire-format parsing must reject malformed lengths, unknown mandatory options, unsupported versions, and unsupported protocols to avoid corrupting backup state.
- Master buffer queues are bounded by `sync_qlen_max`; excess or stopped-state buffers are dropped.
- Sync is eventually consistent and rate-limited; missed datagrams or threshold settings can leave backup state stale.
- Lock ordering between RTNL and `sync_mutex` is handled carefully in startup; changes can deadlock.
- Heterogeneous destination pools are explicitly not supported by sync lookup assumptions.

## Test/Build Signals

- Builds with IPVS sync daemon support.
- Runtime logs announce master or backup sync thread start and stop, multicast interface, sync id, and thread id.
- Tests should cover v0 and v1 encoding/decoding, IPv4/IPv6 records, PE data/name options, sequence options, malformed message rejection, thread start/stop cleanup, multicast socket errors, and backup connection creation/update behavior.
