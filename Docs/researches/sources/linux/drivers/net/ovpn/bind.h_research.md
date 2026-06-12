# Research: sources/linux/drivers/net/ovpn/bind.h

## Purpose
This header defines OpenVPN peer binding structures and source-address matching helpers used by the transport receive path.

## Important APIs/Data Structures
`union ovpn_sockaddr` wraps IPv4 and IPv6 sockaddr forms. `struct ovpn_bind` stores the remote peer sockaddr, local IPv4/IPv6 address, and an RCU head. The inline `ovpn_bind_skb_src_match` compares an skb source IP and UDP source port against a binding. It also declares `ovpn_bind_from_sockaddr` and `ovpn_bind_reset`.

## Control Flow
The inline matcher first rejects a missing bind, then switches on skb protocol. IPv4 requires an AF_INET binding, matching source address, and matching UDP source port. IPv6 does the same with AF_INET6 and `ipv6_addr_equal`. Unsupported skb protocols return false.

## Dependencies
The header depends on IPv4/IPv6 header helpers, UDP header access, skbuff definitions, RCU, spinlock annotations via peer locking, and `struct ovpn_peer` forward declaration.

## Integration Points
Peer lookup and endpoint update code use this header to identify packets from a bound remote. `bind.c` implements the allocation and reset functions. The IO and UDP paths rely on the matcher to prevent packets from a different transport endpoint from being attributed to a peer.

## Risks
Callers must ensure the skb has valid network and UDP transport headers before invoking the matcher. The helper checks source port but not destination/local address; local endpoint validation is handled elsewhere. Bind lifetime is RCU-based, so dereference and reset rules must be preserved.

## Test/Build Signals
Tests should match IPv4 and IPv6 UDP packets against correct and incorrect bindings, reject mismatched families and protocols, and build all include users without circular dependencies.
