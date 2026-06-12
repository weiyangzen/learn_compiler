# Research: sources/linux/net/batman-adv/bridge_loop_avoidance.c

## Purpose
Implements bridge loop avoidance (BLA), coordinating multiple mesh backbone gateways connected to the same bridged LAN. It tracks which backbone gateway claims each client MAC/VLAN, detects duplicate broadcasts and loops, exchanges ARP-based claim control frames, and exposes claim/backbone state through netlink dumps.

## Important APIs/data structures
Exports `batadv_bla_init()`, `batadv_bla_free()`, `batadv_bla_rx()`, `batadv_bla_tx()`, `batadv_bla_check_bcast_duplist()`, `batadv_bla_is_backbone_gw_orig()`, `batadv_bla_is_backbone_gw()`, `batadv_bla_update_orig_address()`, `batadv_bla_status_update()`, `batadv_bla_claim_dump()`, `batadv_bla_backbone_dump()`, and, for DAT builds, `batadv_bla_check_claim()`. Core structures are claim and backbone hash tables, `struct batadv_bla_claim`, `struct batadv_bla_backbone_gw`, the duplicate broadcast ring, CRC state, request counters, and periodic delayed work.

## Control flow
Initialization creates claim/backbone hash tables, duplicate-list state, claim destination magic/group IDs, and periodic work. BLA claim frames are encoded as ARP replies with magic destination fields and types for CLAIM, UNCLAIM, ANNOUNCE, REQUEST, and LOOPDETECT. TX processing first consumes claim frames, then allows or drops traffic based on ownership of the source claim and whether requests are in flight. RX processing drops loopdetect echoes, duplicate multicast/unicast copies, and traffic claimed by another backbone gateway; unclaimed sources are claimed locally. Periodic work purges stale claims/backbones, sends announcements, and emits loopdetect frames. Netlink dump paths iterate hash buckets with generation tracking.

## Dependencies
Uses the shared hash abstraction, hard-interface primary selection, originator lookup, TT global deletion, netlink/genetlink attributes, ARP/VLAN helpers, CRC16, skb CRC32C, workqueues, RCU, krefs, spinlocks, and debug/info logging.

## Integration points
Called from mesh TX/RX paths before normal frame forwarding. Hard-interface primary address changes call BLA address update. DAT calls `batadv_bla_check_claim()` to avoid generating ARP replies for clients claimed by other backbone gateways. Netlink commands consume the claim/backbone dump functions.

## Risks
This file has high concurrency and ownership risk: hash entries use RCU plus krefs, claim ownership changes update CRCs under locks, and delayed work can race with teardown. Packet parsing must reject malformed ARP/VLAN/QinQ frames without consuming legitimate traffic. Incorrect claim state can blackhole broadcasts or create duplicate LAN injection. Loopdetect events queue work that owns a backbone reference.

## Test/build signals
Build depends on `CONFIG_BATMAN_ADV_BLA` and optionally DAT. Runtime signals include BLA debug logs for claim changes, CRC mismatches, requests, announcements, duplicate drops, and loopdetect uevents. Tests should cover claim frame parsing, VLAN-specific claims, request/announce CRC resync, duplicate list aging, TX/RX drop decisions, netlink dump consistency, and shutdown after scheduled work.
