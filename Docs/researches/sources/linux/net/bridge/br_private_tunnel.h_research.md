# Research: sources/linux/net/bridge/br_private_tunnel.h

## Purpose

`br_private_tunnel.h` declares the private bridge VLAN tunnel interfaces. It connects rtnetlink tunnel mapping code, VLAN tunnel storage code, and data-plane ingress/egress tunnel handling for ports that map VLAN IDs to tunnel metadata.

## Important APIs/Data Structures

The key data structure is `struct vtunnel_info`, a parsed netlink tunnel mapping with `tunid`, `vid`, and `flags`. Netlink-facing APIs include `br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, `br_get_vlan_tunnel_info_size()`, `br_fill_vlan_tunnel_info()`, `vlan_tunid_inrange()`, and `br_vlan_tunnel_info()`. VLAN tunnel storage/data-plane APIs include `vlan_tunnel_init()`, `vlan_tunnel_deinit()`, `nbp_vlan_tunnel_info_add()`, `nbp_vlan_tunnel_info_delete()`, `nbp_vlan_tunnel_info_flush()`, `vlan_tunnel_info_del()`, `br_handle_ingress_vlan_tunnel()`, and `br_handle_egress_vlan_tunnel()`.

## Control Flow

With VLAN filtering enabled, VLAN groups initialize tunnel lookup state through `vlan_tunnel_init()` and tear it down through `vlan_tunnel_deinit()`. Netlink parses a tunnel mapping into `vtunnel_info`, applies it to a port VLAN through `br_process_vlan_tunnel_info()` and `nbp_vlan_tunnel_info_add/delete()`, and dumps mappings through the fill/size helpers. The data plane uses ingress handling to translate tunnel metadata to bridge VLAN context and egress handling to attach tunnel metadata for outgoing frames.

When `CONFIG_BRIDGE_VLAN_FILTERING` is disabled, most functions become no-op or success stubs, and add/delete return success without modifying state. This lets callers compile without scattering feature ifdefs.

## Dependencies

The header depends on bridge types from `br_private.h`, netlink attributes, `struct sk_buff`, `struct net_bridge_vlan_group`, `struct net_bridge_vlan`, and VLAN filtering configuration. The implementation relies on metadata destination support and bridge VLAN tables.

## Integration Points

`br_netlink.c` and `br_netlink_tunnel.c` use the netlink-facing declarations. VLAN code uses the initialization, deletion, and data-plane handling declarations. Port flag management integrates with tunnel mappings because disabling `BR_VLAN_TUNNEL` flushes per-port tunnel info in `br_netlink.c`.

## Risks

The fallback stubs can make tunnel operations silently ineffective when VLAN filtering is disabled, so callers and tests must account for build configuration. Tunnel mappings are meaningful only for bridge ports with VLAN tunnel mode enabled; applying them elsewhere is rejected by `br_netlink_tunnel.c`. Data-plane correctness depends on keeping tunnel hash entries synchronized with VLAN lifetime and netlink changes.

## Test/Build Signals

Build coverage should include VLAN filtering enabled and disabled. Runtime tests should initialize a VLAN-filtering bridge, enable port VLAN tunnel mode, add and delete mappings, flush on flag disable, and send ingress/egress tunneled traffic to verify metadata-to-VLAN translation. Negative tests should cover disabled VLAN filtering, unmapped tunnel IDs, and VLAN deletion while tunnel mappings exist.

