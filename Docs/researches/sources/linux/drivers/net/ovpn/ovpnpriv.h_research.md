# Research: sources/linux/drivers/net/ovpn/ovpnpriv.h

## Purpose
This private header defines the per-interface state for an ovpn netdevice and the peer collection used in multi-peer mode.

## Important APIs/Data Structures
- `struct ovpn_peer_collection` owns hash tables indexed by peer id, VPN IPv4 address, VPN IPv6 address, and transport address.
- `struct ovpn_priv` stores the backing `net_device`, ovpn mode, main spinlock, peer collection or single P2P peer, GRO cells, and delayed keepalive work.

## Control Flow
The header only defines state. Runtime control flow is implemented by users such as peer lookup/insert/delete, receive/transmit paths, and keepalive workers.

## Dependencies
It depends on workqueues, GRO cells, and uapi ovpn/if_link mode definitions. Peer pointers are RCU-protected in P2P mode, while multi-peer mode uses hash tables and nulls hlist heads.

## Integration Points
Every ovpn source in this group anchors around `struct ovpn_priv`: netlink resolves it from an ifindex, peer management mutates its peer containers, UDP/TCP paths reach the netdev and mode through it, and stats/drop helpers update the netdev associated with it.

## Risks
Locking semantics are implicit in comments and callers: `ovpn_priv.lock` protects writes, while RCU protects lookup-side visibility. Any new caller must preserve the distinction between P2P single peer and MP hash-table storage.

## Test/Build Signals
Build coverage confirms that uapi enum names and kernel container declarations are available. Runtime validation should exercise P2P and MP peer addition/removal, route lookup, receive classification, and keepalive scheduling against this shared state.
