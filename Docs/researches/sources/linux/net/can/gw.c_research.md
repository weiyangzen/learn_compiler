# Research: sources/linux/net/can/gw.c

## Purpose
`gw.c` implements the CAN gateway/router/bridge netlink facility. It creates CAN-to-CAN forwarding jobs that subscribe to source CAN frames, optionally modify frame fields or checksums, and transmit to a destination CAN netdevice with hop limiting.

## Important APIs/data structures
- `struct cgw_job` stores a gateway route, source/destination devices, filter, flags, hop limit, counters, and an RCU-protected `struct cf_mod`.
- `struct cf_mod` stores preprocessed AND/OR/XOR/SET frame modifications, checksum instructions, selected hot-path function pointers, and optional UID.
- `can_can_gw_rcv()` is the receive callback registered with PF_CAN for a gateway job.
- `cgw_create_job()`, `cgw_remove_job()`, and `cgw_dump_jobs()` are rtnetlink handlers for `RTM_NEWROUTE`, `RTM_DELROUTE`, and `RTM_GETROUTE`.
- `cgw_parse_attr()` validates netlink attributes and compiles modifications/checksums into function pointers.

## Control flow
Module init clamps `max_hops`, initializes per-net gateway lists, creates the job cache, registers a netdevice notifier, and registers rtnetlink handlers for PF_CAN. Job creation requires `CAP_NET_ADMIN`, parses attributes, resolves CAN source/destination devices, rejects invalid loops unless explicitly allowed, registers a PF_CAN filter on the source, and links the job into the per-net list.

On frame reception, `can_can_gw_rcv()` validates CAN vs CAN FD mode, checks skb extension hop count, destination state, ingress-interface loop policy, clones or copies the skb, increments hop count, applies precompiled modifications, validates resulting length, updates checksums, optionally clears timestamps, and transmits via `can_send()`.

## Dependencies
The gateway depends on PF_CAN receive and transmit helpers, CAN skb extensions for `can_gw_hops` and ingress ifindex, rtnetlink message handling, netdevice notifier infrastructure, RCU lists, and CAN gateway uapi attributes.

## Integration points
Rtnetlink is the management API, PF_CAN filters are the data-plane ingress, and `can_send()` is the egress. Net namespace storage `net->can.cgw_list` owns active jobs. Device unregister removes jobs that reference the removed source or destination.

## Risks
Misconfigured loops are mitigated by hop counts but still depend on skb extension integrity. Modification functions can change DLC/length, so post-modification bounds checks are essential. RCU replacement of `cf_mod` by UID updates must not race with receive hot paths. Netlink attribute parsing must keep Classic CAN and CAN FD modification layouts separate.

## Test/build signals
Build signals include rtnetlink handler registration for PF_CAN and the `can_gw` kmem cache. Runtime signals include successful route create/delete/dump, forwarding counters (`handled`, `dropped`, `deleted`), loop prevention via hop limits, and cleanup on CAN netdevice unregister.
