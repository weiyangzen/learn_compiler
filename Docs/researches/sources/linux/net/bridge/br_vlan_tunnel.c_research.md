# Research: sources/linux/net/bridge/br_vlan_tunnel.c

## Purpose
This file implements per-port VLAN-to-tunnel-ID mapping for bridge VLAN tunnel mode. It stores tunnel metadata per VLAN, looks up VLANs by tunnel ID on ingress, and attaches tunnel destination metadata on egress.

## Important APIs/data structures
The key structure is the `tinfo` member of `struct net_bridge_vlan`, containing `tunnel_id` and `tunnel_dst`. `br_vlan_tunnel_rht_params` indexes VLANs in a per-VLAN-group `tunnel_hash` by 64-bit tunnel ID. Public APIs include `vlan_tunnel_info_del()`, `nbp_vlan_tunnel_info_add()`, `nbp_vlan_tunnel_info_delete()`, `nbp_vlan_tunnel_info_flush()`, `vlan_tunnel_init()`, `vlan_tunnel_deinit()`, `br_handle_ingress_vlan_tunnel()`, and `br_handle_egress_vlan_tunnel()`.

## Control flow
Adding a mapping validates that the VLAN exists and does not already have metadata, creates a bridge-mode `metadata_dst` with `IP_TUNNEL_KEY_BIT`, stores the tunnel ID under RCU, and inserts the VLAN into `tunnel_hash`. Deletion removes the hash node and releases the destination metadata. Ingress checks for tunnel info on untagged packets, looks up the tunnel ID, drops the old destination, and applies a hardware-accelerated VLAN tag. Egress clears the bridge VLAN tag and either creates backup-nexthop tunnel metadata or attaches the stored metadata destination.

## Dependencies
The file depends on rhashtable, RCU destination metadata, `net/dst_metadata.h`, IP tunnel metadata helpers, switchdev-visible bridge VLAN state through `br_private.h`, and VLAN group lifetime managed by `br_vlan.c`.

## Integration points
It is initialized and destroyed as part of each VLAN group, called by VLAN option processing when userspace sets tunnel attributes, and used by ingress/egress bridge VLAN packet paths when a port has `BR_VLAN_TUNNEL`.

## Risks
Tunnel metadata lifetime is RCU-sensitive and must release `dst` references exactly once. Duplicate tunnel IDs are rejected by rhashtable insertion, but partial add failures must clear both `tunnel_id` and `tunnel_dst`. Egress handling intentionally avoids `skb_vlan_pop()` for QinQ because it would move an inner VLAN into hwaccel state. Backup nexthop allocation can fail with `-ENOMEM`.

## Test/build signals
Build coverage needs bridge VLAN tunnel support and IP tunnel metadata helpers. Runtime checks should configure VLAN tunnel mappings on a `BR_VLAN_TUNNEL` port, verify tunnel-ID-to-VLAN ingress tagging, egress metadata attachment, duplicate mapping rejection, delete/flush behavior, and QinQ egress preservation.
