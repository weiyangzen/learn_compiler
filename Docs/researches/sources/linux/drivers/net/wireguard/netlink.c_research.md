# Research: sources/linux/drivers/net/wireguard/netlink.c

## Purpose
This file implements WireGuard's generic-netlink control plane: looking up interfaces, dumping device/peer configuration, and applying configuration changes for keys, ports, fwmark, peers, endpoints, allowed IPs, and keepalives.

## Important APIs/Data Structures
- `lookup_interface()` resolves ifindex/ifname to a WireGuard `wg_device`.
- `wg_get_device_start()`, `wg_get_device_dumpit()`, and `wg_get_device_done()` implement multipart dumps.
- `wg_set_device_doit()` applies top-level device settings and nested peers.
- `set_peer()`, `set_allowedip()`, and `set_port()` handle nested configuration updates.
- `struct dump_ctx` tracks dump cursor state across multipart netlink replies.
- Static `genl_family` registers the family name/version with generated split ops.

## Control Flow
GET_DEVICE resolves the target interface, takes rtnl and device-update locks, emits device attributes, then walks peers and their allowed IPs while preserving a cursor if the skb fills. SET_DEVICE resolves the device, checks namespace admin capability for socket-affecting changes, increments the update generation, applies fwmark/listen-port/private-key changes, optionally replaces peers, then parses nested peer arrays. Peer updates may create/remove peers, adjust preshared keys/endpoints/allowed IPs/keepalives, and trigger staged packet sends.

## Dependencies
It depends on local device, peer, socket, queueing, messages, and generated netlink definitions. It uses WireGuard UAPI enums/flags, generic netlink, rtnetlink, socket namespace lookup, kernel capability checks, Curve25519 public-key generation, and constant-time crypto comparison.

## Integration Points
- Registered by `wg_genetlink_init()` from module init.
- Uses generated policies from `generated/netlink.c`.
- Drives peer lifecycle (`peer.c`), allowed-IP trie updates, socket rebinding, cookie key precomputation, Noise precomputation/key expiry, and packet staging.
- Userspace tools configure WireGuard through this path.

## Risks
- Netlink dumps can expose private and preshared keys; comments note SKB zero-on-free support is absent, so secret lifetime in netlink buffers is sensitive.
- Lock ordering across rtnl, `device_update_lock`, peer handshake locks, endpoint locks, and RCU must remain consistent.
- Multipart dump cursor/reference handling must tolerate concurrent peer removal and generation changes.
- Attribute validation partly relies on generated policies; nested `nla_parse_nested()` calls use null policies after generated top-level validation.

## Test/Build Signals
- Build checks the generated/manual callback contract and key length `BUILD_BUG_ON`s.
- Runtime signals include `wg show`, `wg set`, peer add/remove, allowed-IP replace/remove, port/fwmark changes, and multipart dump consistency under concurrent updates.
