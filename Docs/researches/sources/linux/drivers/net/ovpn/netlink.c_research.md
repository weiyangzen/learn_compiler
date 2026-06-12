# Research: sources/linux/drivers/net/ovpn/netlink.c

## Purpose
This file implements the OpenVPN data-channel-offload generic-netlink control plane. It turns userspace requests into peer lifecycle changes, socket attachment, key installation/rotation/deletion, peer queries, and multicast notifications.

## Important APIs/Data Structures
- `ovpn_nl_pre_doit()` and `ovpn_nl_post_doit()` acquire and release the target ovpn netdevice around split generic-netlink operations.
- `ovpn_nl_peer_new_doit()`, `ovpn_nl_peer_set_doit()`, `ovpn_nl_peer_get_doit()`, `ovpn_nl_peer_get_dumpit()`, and `ovpn_nl_peer_del_doit()` are peer management handlers.
- `ovpn_nl_key_new_doit()`, `ovpn_nl_key_get_doit()`, `ovpn_nl_key_swap_doit()`, and `ovpn_nl_key_del_doit()` manage per-peer crypto slots.
- `ovpn_nl_peer_del_notify()`, `ovpn_nl_peer_float_notify()`, and `ovpn_nl_key_swap_notify()` multicast asynchronous state changes to `OVPN_NLGRP_PEERS`.
- The implementation depends on generated `ovpn_nl_family` and netlink policies from `netlink-gen.h`.

## Control Flow
Requests first resolve `OVPN_A_IFINDEX` into `struct ovpn_priv`, then parse nested peer or key attributes under the generated policies. New peers are allocated, their userspace socket fd is resolved, the socket is encapsulated through `ovpn_socket_new()`, attributes are applied with `ovpn_nl_peer_modify()`, and the peer is inserted with `ovpn_peer_add()`. Set operations revalidate attributes, modify fields under locks, and rehash VPN addresses when needed. Get and dump operations serialize peer state, bind endpoints, local ports, and stats into reply skbs. Key operations parse cipher/key-direction material, look up the peer, then call crypto state helpers.

## Dependencies
The file uses generic netlink, netdevice lookup/reference tracking, socket fd lookup, IPv4/IPv6 address helpers, and the local ovpn peer, socket, bind, and crypto APIs. It relies on uapi constants from `<uapi/linux/ovpn.h>`.

## Integration Points
This is the userspace entry point for OpenVPN management daemons. It integrates with peer hashing in `peer.c`, transport socket ownership in `socket.c`, crypto state in the crypto module, and notification consumers subscribed to the ovpn generic-netlink family.

## Risks
The code is concurrency-sensitive because it mixes netdevice references, RCU peer/socket pointers, spinlocks, and skb allocation contexts. Attribute family validation must stay aligned with generated netlink policies and uapi definitions. The source snapshot includes duplicated statements in a few places, which is a build-risk signal if present in the exact tree under test.

## Test/Build Signals
Compile coverage should include generic-netlink generated files and both IPv4/IPv6 attribute paths. Functional signals are successful peer add/set/get/dump/delete flows, UDP and TCP socket rejection rules, key install/get/swap/delete, and multicast notifications on peer deletion, floating, and rekey events.
