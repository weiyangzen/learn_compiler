# Research: sources/linux/net/ipv6/raw.c

## Purpose
This file implements IPv6 raw sockets. It handles raw socket matching and delivery, ICMPv6 error reporting, send/receive syscalls, raw socket options, multicast-routing ioctls, proc listing, and protocol switch registration.

## Important APIs/Data Structures
`raw_v6_hashinfo` is the exported raw socket hash table. `rawv6_prot` is the raw IPv6 `struct proto`, and `inet6_sockraw_ops` is the shared raw/ping socket operations table. Important functions include `raw_v6_match()`, `raw6_local_deliver()`, `raw6_icmp_error()`, `rawv6_rcv()`, `rawv6_sendmsg()`, and `rawv6_recvmsg()`. `struct raw6_sock` stores checksum settings, ICMPv6 filters, and drop counters.

## Control Flow
Inbound raw delivery hashes by next-header, scans matching sockets under RCU, applies address/device matching, checks receive buffer pressure, runs ICMPv6 or mobility-header filters when relevant, clones the skb, and queues it through `rawv6_rcv()`. Receive processing performs xfrm policy checks, resets conntrack, prepares checksum state, validates HDRINCL checksums when needed, and queues the skb. `rawv6_recvmsg()` dequeues data, handles error queues and PMTU notifications, copies payload with checksum verification, fills sockaddr_in6, and emits control messages.

Outbound `rawv6_sendmsg()` validates destination/protocol, parses control messages and flow labels, resolves route and hop limit, and either sends a user-supplied IPv6 header through `rawv6_send_hdrinc()` or appends payload through `ip6_append_data()` followed by `rawv6_push_pending_frames()`. The push path computes the transport checksum at the configured offset for protocols such as ICMPv6 and mobility headers.

## Dependencies
It depends on IPv6 routing/output, datagram control handling, xfrm policy, raw socket hash helpers, ICMPv6 and mobility-header filtering, checksum helpers, multicast routing ioctls, procfs, and generic inet socket operations.

## Integration Points
`rawv6_init()` registers a wildcard SOCK_RAW IPv6 protocol switch. `raw6_proc_init()` registers `/proc/net/raw6`. The IPv6 receive path calls `raw6_local_deliver()` for raw socket taps, and ICMPv6 error handling calls `raw6_icmp_error()`. Ping sockets reuse `inet6_sockraw_ops`.

## Risks
Raw sockets expose many edge cases: checksum offset validation, `IPV6_HDRINCL` behavior, flow label and scope handling, device binding, multicast filters, receive buffer pressure, xfrm policy, and skb ownership across cloned delivery. Sending with a complete user header bypasses `ip6_append_data()` safeguards and must validate MTU and header length locally.

## Test/Build Signals
Signals include AF_INET6/SOCK_RAW creation, bind/connect/send/recv behavior, ICMPv6 filter options, `IPV6_CHECKSUM` and `IPV6_HDRINCL` getsockopt/setsockopt behavior, raw delivery of matching next-header packets, ICMPv6 error queue behavior, `/proc/net/raw6` listing, and multicast routing ioctl paths when enabled.
