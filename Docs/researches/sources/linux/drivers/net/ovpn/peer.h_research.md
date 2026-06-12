# Research: sources/linux/drivers/net/ovpn/peer.h

## Purpose
This header defines the main `struct ovpn_peer` object and declares peer management, lookup, keepalive, endpoint, and reference APIs.

## Important APIs/Data Structures
- `struct ovpn_peer` contains peer identity, VPN addresses, hash entries, socket pointer, TCP-specific queues/parser/callback state, crypto state, dst cache, bind pointer, keepalive timestamps, stats, deletion reason, locks, kref, RCU head, and work items.
- `ovpn_peer_hold()` and `ovpn_peer_put()` are inline kref helpers.
- Public APIs cover allocation, add/delete/free, id/transport/destination lookups, VPN-IP rehashing, source validation, keepalive setup/work, endpoint update, and sockaddr reset.

## Control Flow
The header has no standalone control flow. It defines the fields that peer.c, netlink.c, socket.c, tcp.c, and udp.c mutate in their respective lifecycle phases.

## Dependencies
It includes dst cache and strparser headers plus local crypto, socket, and stats headers. It relies on RCU and kref semantics in implementation files.

## Integration Points
The peer object is the nexus of ovpn transport and control state. Netlink configures it, crypto uses its key state, UDP/TCP send and receive paths attach skbs to it, peer lookup hashes index it, and socket release ultimately drops references to it.

## Risks
The structure mixes fields protected by different mechanisms: RCU for `sock`/`bind`, spinlock for bind and keepalive fields, kref for lifetime, and transport-specific locking for TCP queues. New code must respect those domains to avoid use-after-free or stale endpoint state.

## Test/Build Signals
Build coverage validates that all dependent type definitions are available. Runtime tests should stress reference holds during concurrent delete, TCP detach, UDP shared socket use, keepalive work, and MP/P2P lookup paths.
