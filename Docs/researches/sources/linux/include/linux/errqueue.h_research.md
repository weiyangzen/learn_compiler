# Research: sources/linux/include/linux/errqueue.h

## Purpose
Defines the socket error-queue control block overlay used to carry extended asynchronous network errors.

## Important APIs/Data Structures
`SKB_EXT_ERR(skb)` casts `skb->cb` to `struct sock_exterr_skb`. The structure stores IPv4 or IPv6 packet control metadata, a UAPI `sock_extended_err`, address offset, port, and option-statistics flag.

## Control Flow
Networking code populates the overlay in an skb queued to a socket error queue. Userspace later receives the extended error through socket error APIs.

## Dependencies
Includes `net/ip.h`, optional `linux/ipv6.h`, and `uapi/linux/errqueue.h`.

## Integration Points
Used by IP/IPv6 error reporting, timestamping, ICMP/ICMPv6 errors, and socket-layer error queue delivery.

## Risks
The overlay uses `skb->cb`, so producers and consumers must agree on ownership and lifetime. IPv6 fields only exist when IPv6 is enabled.

## Test/Build Signals
Signals include IPv4 and IPv6 error queue tests, timestamp/error ancillary data validation, and builds with `CONFIG_IPV6` enabled and disabled.
