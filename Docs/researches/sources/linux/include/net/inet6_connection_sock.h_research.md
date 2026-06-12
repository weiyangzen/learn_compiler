# Research: sources/linux/include/net/inet6_connection_sock.h

## Purpose
Declares IPv6-specific helpers for connection-oriented INET sockets, mainly routing and transmit entry points shared by TCP-like protocols.

## Important APIs/Data Structures
APIs include `inet6_csk_route_socket()`, `inet6_csk_route_req()`, and `inet6_csk_xmit()`. The header forward-declares `flowi`, `flowi6`, request sockets, skbs, sockets, and sockaddr types.

## Control Flow
Connection-oriented IPv6 code builds a `flowi6`, routes either an established socket or a request socket, then transmits an skb through `inet6_csk_xmit()` with a generic `flowi`.

## Dependencies
Depends only on Linux integer types in this header, with concrete networking types provided by callers and implementation files.

## Integration Points
Used by IPv6 TCP and related connection-oriented protocols that share `inet_connection_sock` infrastructure but need IPv6 routing and output behavior.

## Risks
The request routing API accepts an optional existing `dst_entry`; callers must manage route lifetime and fallback behavior correctly. Transmit uses generic `flowi`, so the embedded IPv6 fields must be initialized consistently.

## Test/Build Signals
Signals include IPv6 TCP connect/listen/request handling, route lookup for SYN/SYN-ACK paths, and successful IPv6 skb transmission from connection sockets.
