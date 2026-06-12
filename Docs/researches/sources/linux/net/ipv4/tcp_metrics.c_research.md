# Research: sources/linux/net/ipv4/tcp_metrics.c

## Purpose

`tcp_metrics.c` implements the TCP metrics cache shared by IPv4 and IPv6 TCP paths. It stores per-source/per-destination learned transport metrics such as RTT, RTT variance, ssthresh, cwnd, and reordering, plus cached TCP Fast Open information. The cache is used to seed new sockets, save learned values on successful connection close, expose entries through generic netlink, and flush entries during namespace teardown or administrative deletion.

## Important APIs and Data Structures

- `struct tcp_metrics_block` is the cache entry. It contains RCU next linkage, owning net namespace, source and destination `inetpeer_addr`, update stamp, locked-metric bitmask, kernel metric values, Fast Open metrics, and an RCU head.
- `struct tcp_fastopen_metrics` stores cached Fast Open MSS, recurring SYN-loss count, experimental-cookie attempt state, last SYN-loss timestamp, and Fast Open cookie.
- `struct tcpm_hash_bucket` stores one RCU chain head. `tcp_metrics_hash` is the global hash table, and `tcp_metrics_hash_log` controls its size.
- `tcp_metrics_lock` serializes modifications to hash chains and reclaimed entries. `fastopen_seqlock` protects Fast Open subfields copied independently from metric updates.
- `tcp_get_metrics()` is the socket-based lookup/create helper. `__tcp_get_metrics_req()` is the request-socket lookup helper used before a full socket exists.
- `tcp_update_metrics()` saves learned metrics from a successful TCP session.
- `tcp_init_metrics()` applies cached values to a new socket, especially initial ssthresh, cwnd clamp, reordering, and first RTO seeding.
- `tcp_peer_is_proven()` checks whether the request peer has a cached RTT.
- `tcp_fastopen_cache_get()` and `tcp_fastopen_cache_set()` read/write the Fast Open part of an entry.
- `tcp_metrics_nl_family` and `tcp_metrics_nl_ops` expose generic-netlink `GET` and `DEL` operations.

## Control Flow

Lookup starts by encoding socket or request source/destination addresses into `inetpeer_addr`, selecting an IPv4 or IPv6 hash, mixing in the net namespace hash, and reducing it to the metrics table size. `__tcp_get_metrics()` walks the RCU chain and returns either the matching entry, `NULL`, or `TCP_METRICS_RECLAIM_PTR` when a chain is deeper than `TCP_METRICS_RECLAIM_DEPTH`.

When creation is requested and no entry exists, `tcpm_new()` takes `tcp_metrics_lock`, repeats the lookup to handle races, and either allocates a new zeroed entry or reclaims the oldest entry in an over-deep chain. `tcpm_suck_dst()` initializes the entry from destination metrics, copying locked flags and raw RTT/RTTVAR/SSTHRESH/CWND/REORDERING values. It can also clear Fast Open state when reclaiming an entry. `tcpm_check_stamp()` refreshes stale entries from the destination after `TCP_METRICS_TIMEOUT`.

`tcp_update_metrics()` runs when a connection finishes successfully. It confirms the route, skips saving when `sysctl_tcp_nometrics_save` or missing dst applies, clears cached RTT if the session failed to measure RTT, otherwise creates/gets an entry and updates unlocked values. RTT is biased toward avoiding underestimation, RTTVAR is smoothed, ssthresh and cwnd are updated differently for initial slow start, congestion avoidance, and ambiguous phases, and reordering is saved when it differs from the namespace default.

`tcp_init_metrics()` runs for new sockets. It resets `snd_ssthresh` to infinity, looks up the cache, applies locked cwnd clamp, cached ssthresh unless disabled by sysctl, cached reordering, and cached RTT. Cached RTT is used only to seed the initial RTO when it is larger than the current measured SYN RTT; if no RTT sample exists, RTO estimator fields are reset to the conservative fallback timeout.

Fast Open cache reads and writes wrap the `tcpm_fastopen` substructure in `fastopen_seqlock`. Reads copy cached MSS and cookie, including experimental-cookie retry state. Writes can update MSS, successful cookie, experimental try count, and recurring SYN-loss counters.

Generic netlink dump walks all hash buckets under RCU and emits entries for the caller's net namespace. `GET` parses destination and optional source address, looks up one entry, and fills attributes for addresses, age, metric values, and Fast Open data. `DEL` either flushes all entries for a namespace or removes matching entries from one hash bucket under `tcp_metrics_lock`. Namespace exit calls `tcp_metrics_flush_all(NULL)` to remove entries for dead namespaces.

Initialization parses optional `tcpmhash_entries=`, allocates the hash table according to requested slots or RAM-based defaults, registers pernet cleanup, and registers the generic-netlink family.

## Dependencies

This file depends on RCU, spinlocks, seqlocks, jiffies, slab/vmalloc allocation, inetpeer address helpers, destination metrics, net namespaces, TCP socket/request structures, TCP sysctls, generic netlink, IPv6 helpers when enabled, and Fast Open cookie definitions. It is not IPv4-only in behavior despite living under `net/ipv4`; it handles IPv6 entries conditionally.

## Integration Points

- `tcp_init_metrics()` seeds new TCP sockets after route setup.
- `tcp_update_metrics()` is called by TCP close/TIME-WAIT paths after successful sessions.
- `tcp_peer_is_proven()` informs request handling decisions based on cached RTT.
- Fast Open active/client logic uses `tcp_fastopen_cache_get()` and `tcp_fastopen_cache_set()`.
- Userspace tools can inspect and delete entries through the `TCP_METRICS_GENL_NAME` generic-netlink family.
- Per-network namespace cleanup removes metrics belonging to exiting namespaces.

## Risks

- Hash-chain reclamation reuses the oldest entry when chains grow too deep. Bugs in address/net matching or timestamp maintenance could evict useful entries or retain stale state.
- Metric values are read locklessly with `READ_ONCE()` and updated with `WRITE_ONCE()`. The design tolerates approximate values, but adding compound state would require stronger synchronization.
- Fast Open data uses a seqlock separate from the main metrics lock; readers must continue copying through the sequence protocol to avoid torn cookies/counters.
- Cached RTT affects initial RTO. Underestimated or stale RTT can cause spurious retransmissions, while overestimated RTT slows recovery.
- Generic netlink delete/dump operations race with updates by design through RCU and spinlocks; new code must preserve those lifetime rules.

## Test and Build Signals

- Build should cover both IPv4-only and IPv6-enabled configurations, plus generic netlink support.
- Boot-time validation includes successful allocation of `tcp_metrics_hash`, pernet registration, and generic-netlink family registration; failures panic in init.
- Runtime checks should include successful metric learning after connection close, reuse of cached RTT/ssthresh/reordering on later connections, Fast Open cookie cache updates, `GET`/dump netlink output, single-entry deletion, full namespace flush, and namespace teardown without leaked entries.
