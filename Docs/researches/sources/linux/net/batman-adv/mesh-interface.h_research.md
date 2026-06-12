# Research: sources/linux/net/batman-adv/mesh-interface.h

## Purpose
`mesh-interface.h` declares the public interface for the virtual batman-adv mesh netdev implementation and provides the inline kref release wrapper for mesh VLAN objects.

## Important APIs and Data Structures
- Declares `batadv_skb_head_push()` for safe skb header expansion.
- Declares `batadv_interface_rx()` for delivering decapsulated frames into the mesh netdev.
- Declares `batadv_meshif_is_valid()` for netlink/device validation.
- Exposes `batadv_link_ops` for rtnl link registration.
- Declares VLAN object operations: `batadv_meshif_create_vlan()`, `batadv_meshif_vlan_get()`, `batadv_meshif_vlan_release()`, and inline `batadv_meshif_vlan_put()`.
- Uses `struct batadv_meshif_vlan`, `struct batadv_priv`, `struct batadv_orig_node`, `struct sk_buff`, and `struct net_device` from included kernel and local headers.

## Control Flow
- This header contributes control flow only through `batadv_meshif_vlan_put()`, which returns immediately on NULL and otherwise decrements the VLAN kref with `batadv_meshif_vlan_release()` as the release callback.
- The declared APIs define how other files enter mesh transmit/receive support and VLAN lifetime management.

## Dependencies
- Includes `main.h` and kernel kref, netdevice, skb, and type headers.
- Depends on the implementation in `mesh-interface.c` for actual rtnl link behavior and VLAN object release.

## Integration Points
- `main.c` registers `batadv_link_ops` and calls mesh lifecycle operations that are indirectly tied to this netdev implementation.
- `netlink.c` uses `batadv_meshif_is_valid()` for mesh ifindex validation and uses VLAN get/put helpers for VLAN commands.
- Receive handlers in routing/multicast paths call `batadv_interface_rx()` after batman-adv decapsulation.

## Risks
- Because `batadv_meshif_vlan_put()` silently ignores NULL, callers may mask missing VLAN objects unless return paths check get/create failures earlier.
- Any new declarations here become broadly visible through files including mesh-interface support; ABI-like expectations around refcount ownership should be explicit in implementations.
- `batadv_link_ops` is an extern global; registration ordering must ensure the underlying object is initialized before module init registers it.

## Test and Build Signals
- Build coverage should confirm all declared functions match their definitions and feature combinations.
- Useful runtime validation comes from netlink mesh validation, VLAN get/set commands, and repeated VLAN reference acquisition/release under RCU.
