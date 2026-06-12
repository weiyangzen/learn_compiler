# Research: sources/linux/net/bridge/br_netlink_tunnel.c

## Purpose

`br_netlink_tunnel.c` implements the rtnetlink encoding, parsing, and application logic for per-VLAN tunnel mappings on bridge ports. Its job is to expose mappings between bridge VLAN IDs and tunnel IDs, such as VXLAN VNIs stored in `struct br_tunnel_info`, through nested `IFLA_BRIDGE_VLAN_TUNNEL_INFO` attributes. It also supports compact range encoding when consecutive VLAN IDs map to consecutive tunnel IDs.

## Important APIs/Data Structures

Exported APIs are `br_get_vlan_tunnel_info_size()`, `br_fill_vlan_tunnel_info()`, `br_vlan_tunnel_info()`, `br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, and `vlan_tunid_inrange()`. `struct vtunnel_info` is declared in `br_private_tunnel.h` and carries a parsed tunnel ID, VLAN ID, and range flags. Netlink parsing is constrained by `vlan_tunnel_policy[]`, which accepts tunnel ID, VLAN ID, and flags.

The code operates over `struct net_bridge_vlan_group` and `struct net_bridge_vlan`. It tests `br_vlan_should_use()` to skip context-only VLANs and reads each VLAN's `v->tinfo.tunnel_id` and `v->tinfo.tunnel_dst` to decide whether the mapping exists.

## Control Flow

Dump sizing starts at `br_get_vlan_tunnel_info_size()`, which counts active tunnel mappings under RCU using `__get_num_vlan_tunnel_infos()`. Consecutive VLANs with consecutive tunnel IDs are counted as a begin/end range pair; singleton mappings count as one nested record.

Dump filling uses `br_fill_vlan_tunnel_info()`. It walks the sorted VLAN list, skips inactive or unmapped entries, groups adjacent eligible mappings, and emits either one mapping or a range begin/end pair through `br_fill_vlan_tinfo_range()`. Each mapping is encoded as a nested `IFLA_BRIDGE_VLAN_TUNNEL_INFO` containing `IFLA_BRIDGE_VLAN_TUNNEL_ID`, `IFLA_BRIDGE_VLAN_TUNNEL_VID`, and `IFLA_BRIDGE_VLAN_TUNNEL_FLAGS`.

Configuration input is parsed by `br_parse_vlan_tunnel_info()`, which rejects missing tunnel ID or VLAN ID and rejects VLAN IDs at or above `VLAN_VID_MASK`. `br_process_vlan_tunnel_info()` then implements the state machine for singleton, range begin, and range end payloads. For a range end it verifies that VLAN span and tunnel-ID span match, applies each mapping through `br_vlan_tunnel_info()`, and coalesces `br_vlan_notify()` calls for changed VLAN ranges.

## Dependencies

The file depends on netlink attribute helpers, bridge VLAN internals, `net/dst_metadata.h`, `uapi/linux/if_bridge.h`, `br_private.h`, and `br_private_tunnel.h`. Actual mutation is delegated to VLAN tunnel storage helpers `nbp_vlan_tunnel_info_add()`, `nbp_vlan_tunnel_info_delete()`, and `nbp_vlan_group()`, which are declared in `br_private_tunnel.h` and implemented in the VLAN tunnel code when `CONFIG_BRIDGE_VLAN_FILTERING` is enabled.

## Integration Points

`br_netlink.c` calls `br_parse_vlan_tunnel_info()` and `br_process_vlan_tunnel_info()` while processing `IFLA_AF_SPEC`, but only for bridge ports with `BR_VLAN_TUNNEL` enabled. It also calls `br_get_vlan_tunnel_info_size()` and `br_fill_vlan_tunnel_info()` while dumping VLAN AF data for those ports. Notifications are sent through `br_vlan_notify()` with `RTM_NEWVLAN`, matching the bridge VLAN notification path rather than a separate tunnel-specific event family.

## Risks

Range handling is correctness-critical. A malformed begin/end sequence, mismatched VLAN and tunnel spans, or nested range begin is rejected, but partial application can occur if an error is returned after some mappings in a range have already changed. Dump sizing and dump filling must use equivalent eligibility tests; sizing checks `tunnel_id`, while filling checks `tunnel_dst`, so storage invariants must ensure those fields are synchronized. The APIs require a valid bridge port; calling them for bridge master entries is rejected.

## Test/Build Signals

Build signals come from `CONFIG_BRIDGE_VLAN_FILTERING` and bridge netlink compilation. Runtime tests should enable `vlan_tunnel` on a port, add single mappings and ranges, delete them, and dump with `bridge vlan tunnelshow` or equivalent rtnetlink tooling. Negative tests should cover missing netlink attributes, invalid VLAN IDs, range end without range begin, new begin before end, mismatched tunnel/VLAN spans, and attempts to configure tunnel mappings on a non-port or a port without `BR_VLAN_TUNNEL`.

