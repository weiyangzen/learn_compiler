# Research: sources/linux/net/ipv6/reassembly.c

## Purpose
This file implements normal IPv6 fragment reassembly for the IPv6 protocol stack. It registers the IPv6 Fragment header protocol handler, manages per-namespace fragment queues and sysctls, validates fragments, rebuilds complete packets, and reports reassembly statistics/errors.

## Important APIs/Data Structures
The global fragment engine is `ip6_frags`, an `inet_frags` instance using cache name `ip6-frags`. Per namespace fragment state lives in `net->ipv6.fqdir`. `frag_protocol` registers `ipv6_frag_rcv()` as the `IPPROTO_FRAGMENT` handler. Fragment queues use `struct frag_queue` and are keyed by ID, source, destination, defrag user `IP6_DEFRAG_LOCAL_DELIVER`, and sometimes input interface.

## Control Flow
`ipv6_frag_rcv()` rejects packets already marked fragmented, increments reassembly request stats, validates payload and fragment header availability, handles atomic fragments by skipping the fragment header and marking the skb, rejects first fragments missing upper-layer headers with ICMPv6 parameter problem, finds the queue, and calls `ip6_frag_queue()`. Queueing validates offset/end bounds, final-fragment consistency, 8-byte alignment, zero-length fragments, checksum state, skb trimming, duplicate/overlap insertion, ECN tracking, memory accounting, max fragment size, and first-fragment next-header offset. When complete, `ip6_frag_reasm()` removes the Fragment header, restores the previous next-header field, updates payload length, ECN, control block fields, checksum state, and reassembly stats, then returns the rebuilt packet.

## Dependencies
It depends on the shared IPv6 fragment infrastructure in `net/ipv6_frag.h`, IPv6 protocol registration, ICMPv6 error generation, SNMP/IPSTATS counters, sysctl registration, skb checksum helpers, and pernet namespace lifecycle.

## Integration Points
`ipv6_frag_init()` initializes fragment infrastructure, registers the `IPPROTO_FRAGMENT` handler through `inet6_add_protocol()`, registers global and per-net sysctls, and installs pernet fragment state. The IPv6 receive path invokes the registered handler when it encounters Fragment headers. `/proc/net/sockstat6` reads fragment queue state initialized here.

## Risks
Malformed fragments require precise behavior: oversize payloads and unaligned non-final fragments may trigger ICMP parameter problems, overlaps must fail reassembly, duplicate fragments must be dropped, and truncated first fragments must produce code 3 parameter problems. Queue locking and skb ownership are subtle because queued fragments are consumed until completion or timeout.

## Test/Build Signals
Signals include successful registration of the fragment protocol, sysctls `ip6frag_high_thresh`, `ip6frag_low_thresh`, `ip6frag_time`, reassembly success/failure counter changes, atomic fragment handling, overlap/duplicate/timeout tests, ICMPv6 parameter problem generation for malformed fragments, and clean namespace/module teardown.
