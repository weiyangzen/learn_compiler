# Research: sources/linux/net/netfilter/ipvs/ip_vs_conn.c

## Purpose
This file implements the IPVS connection table and connection lifecycle. It covers hashing/lookup, double-hash NAT lookup, dynamic table resizing, connection creation/expiry, destination binding, template validation, procfs dumps, random drop under pressure, and per-net/global initialization.

## Important APIs/Data Structures
Key state includes global `ip_vs_conn_tab_bits`, `ip_vs_conn_tab_size`, slab cache `ip_vs_conn_cachep`, per-net `ipvs->conn_tab`, `conn_count`, `conn_tab_changes`, and `conn_resize_work`. Connections use `struct ip_vs_conn` hash nodes `hn0` and `hn1`, timers, refcounts, `control` chains, destination/app pointers, forwarding flags, protocol state, and optional persistence-engine data. Hash tables are `struct ip_vs_rht` with bucket locks, seqcounts, table ids, thresholds, and `new_tbl` for resize migration.

## Control Flow
`ip_vs_conn_new` allocates a connection, initializes tuple fields, persistence data, counters, destination, transmitter, app binding, conntrack flag, and hashes it. Lookups use `ip_vs_conn_in_get`, `ip_vs_ct_in_get`, and `ip_vs_conn_out_get`, walking current and resizing tables under RCU and checking tuple fields. `ip_vs_conn_fill_cport` rehashes no-client-port connections once the client port becomes known. `conn_resize_work_handler` allocates a new table, publishes it, migrates buckets with seqcount protection, swaps tables, and frees the old table after RCU.

## Dependencies
The file depends on IPVS core/protocol/destination APIs, siphash/jhash/random, timers, RCU, hlist bit locks, seq_file/procfs, sysctl conditionals, slab cache, workqueues, and optional IPv6.

## Integration Points
Schedulers and packet handlers create and look up connections through exported IPVS APIs. Destination binding updates `ip_vs_dest` counters and chooses transmit functions from `ip_vs_xmit`. App binding integrates with `ip_vs_app.c`; conntrack integration calls NFCT helpers when enabled. Per-net init creates `/proc/net/ip_vs_conn` and `/proc/net/ip_vs_conn_sync`.

## Risks
Concurrency is the main risk: hash/unhash, rehash, and resize must coordinate RCU readers, bucket locks, seqcounts, and per-connection locks. Reference-count mistakes can leak or prematurely free connections. Template invalidation uses `dport = 0xffff` as a non-hash marker. Random dropping must avoid controlled connections and active templates incorrectly.

## Test/Build Signals
Build with IPVS core, IPv6, procfs, sysctl, NFCT, and multiple protocol configs. Runtime signals include connection creation/lookup in inbound and outbound directions, NAT double-hash lookup, resize growth/shrink, no-client-port rehash, destination bind/unbind counters, app binding, timer expiry, flush on netns cleanup, proc dumps, and random drop behavior under pressure.
