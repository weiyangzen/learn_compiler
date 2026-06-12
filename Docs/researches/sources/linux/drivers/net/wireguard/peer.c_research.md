# Research: sources/linux/drivers/net/wireguard/peer.c

## Purpose
This file implements WireGuard peer allocation, publication, removal, and final reference-counted cleanup.

## Important APIs/Data Structures
- `wg_peer_create()` allocates and initializes a peer, including handshake state, queues, timers, NAPI, endpoint cache, cookies, and list/hash membership.
- `wg_peer_get_maybe_zero()` safely takes a peer reference if it is still alive.
- `wg_peer_put()` releases peer references through kref.
- `wg_peer_remove()` and `wg_peer_remove_all()` mark peers dead, remove them from lookup/configuration structures, and schedule final cleanup.
- `wg_peer_init()` / `wg_peer_uninit()` manage the peer cache.

## Control Flow
Creation checks the per-device peer limit, allocates from the peer cache, initializes all peer-owned synchronization and queues, initializes Noise and timers, registers NAPI, inserts the peer into the public-key table and device list, and bumps the device generation. Removal marks a peer dead, removes allowed IPs and hash membership, clears staged packets and timers, unregisters NAPI, and drops references. Final kref release waits through RCU before freeing keypairs, endpoint cache, queues, and memory.

## Dependencies
It depends on local device, peer, timers, queueing, noise, peer lookup, allowed-IP, and cookie APIs. It also uses Linux slab caches, kref, RCU, NAPI, list/hlist, and netdevice stats helpers.

## Integration Points
- Netlink calls create/remove/remove-all during configuration.
- Device teardown removes all peers.
- Send/receive paths take peer refs from packet/key/lookup state and release through `wg_peer_put()`.
- Timers and work items are per-peer and must be stopped during removal.

## Risks
- Peer lifetime is central to WireGuard; incorrect kref/RCU sequencing can cause leaks or use-after-free in packet workers.
- `is_dead` must be set before removal from data structures so lookup and dump paths can detect stale cursors.
- Creation publishes into multiple structures; partial failure paths must unwind without leaving peer-visible state.
- NAPI deletion and workqueue references must coordinate with packet queues.

## Test/Build Signals
- Build requires the peer cache and all embedded structs to match their users.
- Runtime signals include peer add/remove, replace-all, packet activity during peer deletion, NAPI teardown, and device destruction.
