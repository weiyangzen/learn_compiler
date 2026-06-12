# Research: sources/linux/net/ipv4/ip_fragment.c

## Purpose

`ip_fragment.c` implements IPv4 fragment reassembly on top of the generic INET fragment queue core. It defines IPv4 fragment keys and queue state, handles timeout ICMP behavior, looks up/creates queues, validates and inserts fragments, detects overlaps/duplicates and too-far fragment streams, rebuilds complete datagrams with ECN/DF/PMTU metadata, provides defrag helpers, registers per-net sysctls, and initializes the IPv4 fragment subsystem.

## Important APIs/Data Structures

- Exported APIs are `ip_defrag()` and `ip_check_defrag()`. Initialization entry is `ipfrag_init()`.
- `struct ipq` embeds `struct inet_frag_queue` and adds IPv4 ECN aggregate state, largest DF fragment size, input interface index, peer route-id snapshot, and optional `struct inet_peer`.
- Fragment identity is `struct frag_v4_compare_key`: source, destination, user, l3mdev/vif, IP id, and protocol.
- `ip4_frags` is the `struct inet_frags` instance providing IPv4 constructor/destructor, queue size, expire callback, cache name, and rhashtable parameters.
- Sysctls expose per-net `ipfrag_high_thresh`, `ipfrag_low_thresh`, `ipfrag_time`, `ipfrag_max_dist`, plus deprecated `ipfrag_secret_interval`.

## Control Flow

- `ip_defrag()` increments reassembly request stats, finds the l3mdev context, looks up or creates an `ipq` through `ip_find()`, locks the queue, calls `ip_frag_queue()`, then releases queue references.
- `ip_frag_queue()` rejects already-complete queues, optionally reinitializes queues whose peer `rid` advanced too far, decodes offset/MF/DF/header length, validates final/non-final length constraints, trims the skb to fragment payload, inserts through `inet_frag_queue_insert()`, updates meat/len/ECN/max-size/iif/timestamps, and triggers `ip_frag_reasm()` once first and last fragments cover the full length.
- `ip_frag_reasm()` kills the queue, merges ECN through `ip_frag_ecn_table`, prepares and finishes generic reassembly, validates total length <= 65535, restores device and IP header fields, records `frag_max_size`, sets DF plus `IPSKB_FRAG_PMTU` when the largest fragment had DF, recomputes checksum, and records success.
- Overlaps and corrupt length cases kill the whole queue and increment reassembly failure/overlap stats. Exact duplicates are dropped without preserving the skb.
- `ip_expire()` handles timer expiry, kills the queue, flushes if namespace is dead, records timeout stats, pulls the first fragment if available, reroutes it, and sends ICMP Fragment Reassembly Timeout only for eligible local-host cases.
- `ip_check_defrag()` is a defensive helper for callers holding an arbitrary Ethernet/IP skb; it validates header shape, clones if shared, pulls/trims to total length, clears IPCB, and calls `ip_defrag()` only for actual fragments.
- Per-net init allocates `net->ipv4.fqdir`, sets default thresholds/timeouts/max distance, registers sysctls, and per-net exit pre-flushes then destroys the fqdir.

## Dependencies

- Depends on `inet_fragment.c` for queue allocation, insertion, killing, flushing, reassembly preparation/finish, and head pulling.
- Uses routing for timeout ICMP route lookup, ICMP generation, INET peer tracking for `ipfrag_max_dist`, l3mdev, ECN helpers, netfilter IPv4 headers, skb checksum/trim/orphan helpers, per-net sysctl registration, rhashtable, and IPv4 statistics.

## Integration Points

- `ip_input.c` calls `ip_defrag()` for local delivery fragments and Router Alert fragments.
- Netfilter and other users pass distinct `IP_DEFRAG_*` user ids so queues are separated by consumer and ICMP timeout policy can skip non-local users.
- The generic fragment subsystem calls `ip4_frag_init()` and `ip4_frag_free()` for queue construction/destruction.
- `ipfrag_init()` is part of IPv4 stack initialization and registers per-net operations.

## Risks

- Reassembly correctness is security-sensitive: overlaps kill the queue, zero-length fragments are rejected, and inconsistent final lengths are treated as corruption.
- Queue timeout ICMP must not send inappropriate errors for AF_PACKET, conntrack, bridge, or non-local flows.
- `ipfrag_max_dist` uses shared peer state and can reset queues under fragment storms; mistakes can drop valid fragmented traffic or allow memory pressure attacks.
- DF/PMTU metadata on reassembled packets avoids forwarding a large DF skb when original fragments were smaller. Incorrect max-size handling can break PMTU semantics.
- Namespace teardown relies on fqdir dead/high-threshold flags and queue flushing to avoid use-after-free.

## Test/Build Signals

- Runtime validation should cover in-order and out-of-order reassembly, duplicate fragments, overlaps, malformed offsets/lengths, ECN combinations, oversized reassembly, timeout ICMP, conntrack/no-ICMP users, l3mdev-separated queues, and sysctl threshold pressure.
- Useful counters are `IPSTATS_MIB_REASMREQDS`, `REASMOKS`, `REASMFAILS`, `REASMTIMEOUT`, and `REASM_OVERLAPS`.
- Build coverage should include `CONFIG_SYSCTL`, l3mdev, netfilter IPv4, and INET peer support.
