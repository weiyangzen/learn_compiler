# Research: sources/linux/drivers/net/ipvlan/ipvlan_l3s.c

## Purpose

`ipvlan_l3s.c` implements ipvlan L3S mode integration with l3mdev and netfilter. L3S mode differs from regular L3 mode by letting the main stack receive packets first and then retargeting local input to the matching ipvlan device late in the input path.

## Important APIs/data structures

- Per-network namespace state: `struct ipvlan_netns` stores `ipvl_nf_hook_refcnt`.
- Namespace registration: `ipvlan_l3s_init()` and `ipvlan_l3s_cleanup()` register/unregister `ipvlan_net_ops`.
- Device mode hooks: `ipvlan_l3s_register()`, `ipvlan_l3s_unregister()`, and `ipvlan_migrate_l3s_hook()` manage hooks when a port enters/leaves L3S or moves namespaces.
- Packet lookup helper: `ipvlan_skb_to_addr()` verifies that `skb->dev` is an ipvlan port in `IPVLAN_MODE_L3S`, parses the L3 header with `ipvlan_get_L3_hdr()`, and resolves the destination address with `ipvlan_addr_lookup()`.
- l3mdev ops: `ipvl_l3mdev_ops.l3mdev_l3_rcv = ipvlan_l3_rcv`.
- Netfilter ops: `ipvl_nfops` hooks IPv4 and, when enabled, IPv6 `NF_INET_LOCAL_IN` at `INT_MAX` priority.

## Control flow

L3S registration installs netfilter hooks for the relevant net namespace and sets `dev->l3mdev_ops` plus `IFF_L3MDEV_RX_HANDLER` on the master device. `ipvlan_l3_rcv()` is invoked by l3mdev receive handling, finds the target ipvlan address, and performs IPv4 or IPv6 route input lookup using the slave device as the logical ingress.

The local-input netfilter hook `ipvlan_nf_input()` runs late on accepted local packets. If the packet maps to an ipvlan address, it changes `skb->dev` and `skb_iif` to the ipvlan netdevice, updates IPv6 control block ingress when relevant, and counts RX bytes on the matching ipvlan device before returning `NF_ACCEPT`.

Reference counting prevents duplicate hook registration when multiple ports in the same namespace use L3S. Namespace migration registers the hook in the new netns before decrementing the old netns reference.

## Dependencies

This file depends on `ipvlan.h` and core ipvlan helpers from `ipvlan_core.c`. It uses netfilter (`nf_register_net_hooks()`, `nf_unregister_net_hooks()`), l3mdev operations, IPv4 route input (`ip_route_input_noref()`), IPv6 route input lookup when `CONFIG_IPV6` is enabled, pernet operations, and RTNL serialization for mode changes.

## Integration points

- `ipvlan_set_port_mode()` in `ipvlan_main.c` calls register/unregister when entering or leaving `IPVLAN_MODE_L3S`.
- `ipvlan_device_event()` in `ipvlan_main.c` calls `ipvlan_migrate_l3s_hook()` on namespace moves.
- `ipvlan_handle_frame()` in `ipvlan_core.c` passes packets in L3S mode so this file's l3mdev/netfilter path can handle them.
- Uses `ipvlan_count_rx()` from `ipvlan_core.c` for local-input accounting.

## Risks

- Hook reference count imbalance can leave stale hooks or unregister active hooks; `WARN_ON` checks catch some impossible states but not all logical misuse.
- The hook mutates `skb->dev` and ingress metadata late in local input, so ordering relative to other netfilter consumers is important.
- IPv6 route lookup sets `skb_dst` from `ip6_route_input_lookup()` without explicit error handling in this file; callers must tolerate route errors in skb dst state.
- Namespace migration must be RTNL-protected to keep `port->pnet`, hook refs, and device registration coherent.

## Test/build signals

- Build coverage includes `CONFIG_IPVLAN_L3S`, netfilter, and optional `CONFIG_IPV6`.
- Runtime checks should create L3S ipvlan devices, assign IPv4/IPv6 addresses, verify local delivery lands on the ipvlan interface, and confirm regular master input still passes when no address matches.
- Namespace move tests should confirm hook migration and absence of leaked hooks on namespace teardown.
- Stats checks should verify L3S RX accounting increases on the ipvlan device, not only on the master.
