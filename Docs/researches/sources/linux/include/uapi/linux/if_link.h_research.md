# Research: sources/linux/include/uapi/linux/if_link.h

## Purpose
Exports the rtnetlink link attribute ABI used to describe network interfaces, link statistics, and per-link-driver configuration blocks such as VLAN, VXLAN, bridge, bond, VF, MACsec, VRF, XFRM, GENEVE, GTP, RMNET, and related virtual devices.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IF_LINK_H`, 79 object-like macros, 3 function-like macros, 25 named struct/union declarations, 70 enum declarations. Named structures/unions: `rtnl_link_stats`, `rtnl_link_stats64`, `rtnl_hw_stats64`, `rtnl_link_ifmap`, `ifla_bridge_id`, `ifla_cacheinfo`, `ifla_vlan_flags`, `ifla_vlan_qos_mapping`, `tunnel_msg`, `ifla_vxlan_port_range`, `ifla_geneve_port_range`, `ifla_vf_mac`, `ifla_vf_broadcast`, `ifla_vf_vlan`, `ifla_vf_vlan_info`, `ifla_vf_tx_rate`, `ifla_vf_rate`, `ifla_vf_spoofchk`, plus 7 more. Enum namespaces: `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `in6_addr_gen_mode`, `<anonymous>`, `br_stp_mode`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `macvlan_mode`, `macvlan_macaddr_mode`, `<anonymous>`, `<anonymous>`, `<anonymous>`, plus 52 more. Function-like helper macros: `IFLA_RTA(r)`, `IFLA_PAYLOAD(n)`, `IFLA_STATS_FILTER_BIT(ATTR)`. Dominant constant families: `XDP_FLAGS` (7), `RMNET` (6), `IFLA_VF` (5), `IFLA_BOND` (3), `PORT` (3), `IFLA_VLAN` (2), `MACVLAN` (2), `IFLA_VRF` (2).

Representative constants and aliases:
- `IFLA_COST` = `IFLA_COST`
- `IFLA_PRIORITY` = `IFLA_PRIORITY`
- `IFLA_MASTER` = `IFLA_MASTER`
- `IFLA_WIRELESS` = `IFLA_WIRELESS`
- `IFLA_PROTINFO` = `IFLA_PROTINFO`
- `IFLA_MACVLAN_MAX` = `(__IFLA_MACVLAN_MAX - 1)`
- `IFLA_GTP_MAX` = `(__IFLA_GTP_MAX - 1)`
- `IFLA_OFFLOAD_XSTATS_HW_S_INFO_MAX` = `\`
- `RMNET_FLAGS_EGRESS_MAP_CKSUMV5` = `(1U << 5)`
- `IFLA_RMNET_MAX` = `(__IFLA_RMNET_MAX - 1)`
- `IFLA_MCTP_MAX` = `(__IFLA_MCTP_MAX - 1)`
- `IFLA_DSA_MAX` = `(__IFLA_DSA_MAX - 1)`
- `IFLA_OVPN_MAX` = `(__IFLA_OVPN_MAX - 1)`
- `IFLA_TXQLEN` = `IFLA_TXQLEN`

## Control Flow
User space sends or receives RTM_*LINK netlink messages with nested IFLA_* attributes; generic attributes identify the device and IFLA_LINKINFO/IFLA_INFO_DATA selects a link-kind-specific enum namespace.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/netlink.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
iproute2-style tooling, rtnetlink parsers, NIC drivers, virtual netdev drivers, bridge/bond/team stacks, and namespace code all consume these numeric attributes as a stable kernel-user contract.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
The header is large and heavily nested; mistakes usually come from using an attribute in the wrong link-kind namespace, assuming 32-bit stats are enough, or treating enum order as reusable outside rtnetlink ABI.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Signals are UAPI header compilation, rtnetlink dump/newlink/changelink tests, iproute2 compatibility, and netlink policy checks in the kernel paths that accept each IFLA_* family. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
