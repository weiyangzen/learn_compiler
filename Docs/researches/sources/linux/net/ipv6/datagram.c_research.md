# Research: sources/linux/net/ipv6/datagram.c

## Purpose
`datagram.c` contains common IPv6 datagram support shared by UDP/raw-style sockets. It handles connected datagram route caching, IPv4-mapped connect fallback, error queue delivery, received ancillary data, transmit control-message parsing, and proc-style socket sequence formatting.

## Important APIs/data structures
The main public APIs are `ip6_datagram_connect()`, `ip6_datagram_dst_update()`, `ipv6_recv_error()`, `ipv6_recv_rxpmtu()`, `ip6_datagram_recv_ctl()`, and `ip6_datagram_send_ctl()`. Key data structures include `struct flowi6`, `struct ipv6_pinfo`, `struct ipcm6_cookie`, `struct ipv6_txoptions`, `struct sock_exterr_skb`, and `struct ip6_mtuinfo`.

## Control flow
Connect first handles AF_INET/v4-mapped cases, validates IPv6 scope and flow label, records peer state, then calls `ip6_datagram_dst_update()` to build a flow key, apply flow-label options, resolve a route, and cache it on the socket. Error paths clone or allocate skbs with `sock_extended_err` metadata and queue them to `sk_error_queue`. Receive-control paths translate requested socket options into cmsgs. Send-control parsing walks cmsghdrs, validates lengths/capabilities, and populates source address, output interface, flowinfo, hop/destination/routing headers, hop limit, traffic class, and dontfrag.

## Dependencies
This file depends on IPv6 route lookup, flow label lookup, address configuration checks, anycast validation, XFRM-visible flow classification, error queue helpers, cmsg helpers, and IPv4 datagram compatibility paths.

## Integration points
UDP/raw IPv6 sockets use these helpers for `connect(2)`, `recvmsg(MSG_ERRQUEUE)`, `IPV6_RECV*` cmsgs, and `sendmsg()` control data. It also integrates with PMTU notification and old RFC 2292 socket-option compatibility.

## Risks
Control-message parsing is user-input-heavy, so length, capability, and duplicate-option validation are critical. Route-cache update mutates socket source/receive addresses and may rehash sockets. Error queue address offsets must remain valid for IPv4, IPv6, and zero-payload local errors.

## Test/build signals
Exports via `EXPORT_SYMBOL_GPL` are the primary build signal for transport modules. Runtime tests should cover IPv6 and v4-mapped connect, scoped link-local destinations, `IPV6_PKTINFO` source validation including anycast, hop/destination/routing cmsgs, `MSG_ERRQUEUE`, `IPV6_RECVPATHMTU`, and proc socket formatting.
