# Research: sources/linux/include/net/transp_v6.h

## Purpose
This header declares IPv6 transport-protocol initialization, teardown, ancillary-data handling, and proc-sequence helpers for raw, UDP, TCP, and ping over IPv6.

## Important APIs/Data Structures
- External protocol objects: `rawv6_prot`, `udpv6_prot`, `tcpv6_prot`, and `pingv6_prot`.
- Initialization/exit pairs for extension headers, fragmentation, ping, raw, UDP, and TCP IPv6 support.
- `ip6_datagram_recv_ctl()`, `ip6_datagram_recv_common_ctl()`, `ip6_datagram_recv_specific_ctl()`, and `ip6_datagram_send_ctl()` handle control messages.
- `__ip6_dgram_sock_seq_show()` and `ip6_dgram_sock_seq_show()` emit proc-style socket rows.
- `LOOPBACK4_IPV6` and `IPV6_SEQ_DGRAM_HEADER` provide formatting constants.

## Control Flow
IPv6 networking initialization calls the declared init functions to install protocol handlers and supporting extension/fragment infrastructure. Socket send paths parse control messages through `ip6_datagram_send_ctl()`, receive paths emit ancillary control data through the receive helpers, and proc iteration uses the sequence-show helper for UDP-like IPv6 sockets.

## Dependencies
The header depends on IPv6 flow types, socket/message types, proc sequence files, and protocol registration objects supplied by the IPv6 stack. It is only declarations and inline wrapper logic.

## Integration Points
It connects IPv6 protocol module setup with rawv6, udpv6, tcpv6, pingv6, datagram socket control-message handling, and `/proc` socket diagnostics.

## Risks
Initialization order matters: transports depend on extension-header and fragmentation infrastructure. Control-message parsing affects routing, hop limits, packet info, and error reporting, so callers must pass initialized `flowi6`, `ipcm6_cookie`, and message structures. Proc output format is user-visible.

## Test/Build Signals
Build signal is linkage against IPv6 transport implementations. Runtime tests should cover IPv6 transport module init/exit, sendmsg/recvmsg control messages, UDP/TCP/raw/ping socket creation, fragmentation handling, and proc row formatting.
