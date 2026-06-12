# Research: sources/linux/drivers/net/ovpn/peer.c

## Purpose
This file manages OpenVPN peer allocation, endpoint binding, peer lookup, insertion/removal, keepalive processing, endpoint floating, and peer lifetime.

## Important APIs/Data Structures
- `ovpn_peer_new()` initializes peer state, crypto, stats, locks, dst cache, and netdev reference tracking.
- `ovpn_peer_add()`, `ovpn_peer_del()`, and `ovpn_peers_free()` mutate P2P or MP peer collections.
- Lookup APIs include `ovpn_peer_get_by_id()`, `ovpn_peer_get_by_transp_addr()`, `ovpn_peer_get_by_dst()`, and `ovpn_peer_check_by_src()`.
- `ovpn_peer_endpoints_update()` learns local endpoints and handles peer floating.
- `ovpn_peer_keepalive_set()` and `ovpn_peer_keepalive_work()` implement periodic keepalive and expiry behavior.

## Control Flow
New peers start with default tx/rx id parity, empty VPN addresses, initialized crypto/stats, and an initialized dst cache. P2P insertion replaces any existing peer and toggles carrier state; MP insertion hashes by id, VPN address, and optionally transport endpoint. Deletion removes table entries under `ovpn->lock`, sends a netlink notification, queues socket release and peer puts on a local release list, then drops locks before potentially sleeping release work. Receive-side lookup can use peer id, transport source, or VPN route-derived destination. Keepalive scans peers, removes expired peers, and schedules per-peer keepalive packet work.

## Dependencies
The file depends on local bind, crypto, socket, netlink, pktid, I/O, and stats APIs plus kernel RCU, dst cache, routing, IPv4/IPv6, and hash helpers.

## Integration Points
Netlink calls this file for peer create/update/delete and VPN-address rehashing. UDP receive uses transport and peer-id lookups; transmit uses destination lookups. Socket release is coordinated through `ovpn_socket_release()`, and peer floating is reported through netlink.

## Risks
Peer lifetime is complex: RCU lookup, kref holds, socket detachment, and netdevice references must stay ordered. Hash reinsertions during endpoint float can race with lookup and rely on nulls-list restart logic. Keepalive removal must avoid sleeping while `ovpn->lock` is held. The source snapshot shows duplicate lines in comments and code-adjacent areas, so a clean compiler pass is an important signal.

## Test/Build Signals
Useful signals include MP duplicate-id rejection, P2P replacement, UDP peer floating, VPN IPv4/IPv6 route lookup, reverse-path source checks, peer expiry, keepalive sends, and teardown with peers filtered by socket.
