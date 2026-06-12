# Research: sources/linux/net/batman-adv/netlink.c

## Purpose
`netlink.c` implements the batman-adv generic netlink family. It defines the attribute policy, multicast groups, mesh/hard-interface/VLAN get and set commands, throughput meter commands and notifications, object lookup helpers, pre/post operation reference management, dump integration for other subsystems, and family registration.

## Important APIs and Data Structures
- Global `batadv_netlink_family` describes family name, version, max attribute, policy, namespace support, callbacks, operations, reserved command range, and multicast groups.
- `batadv_netlink_policy` validates all supported `BATADV_ATTR_*` attributes by type or fixed Ethernet-address length.
- Internal operation flags indicate whether a command needs a mesh interface, hard interface, or VLAN object; these control `info->user_ptr[0]` and `info->user_ptr[1]`.
- Multicast groups are config notifications and tp-meter notifications.
- Mesh APIs include fill, get, set, and notify helpers.
- Hard-interface APIs include fill, get, set, dump, and notify helpers.
- VLAN APIs include fill, get, set, and notify helpers.
- Exported helpers include `batadv_netlink_get_meshif()`, `batadv_netlink_get_hardif()`, `batadv_netlink_tpmeter_notify()`, `batadv_netlink_register()`, and `batadv_netlink_unregister()`.

## Control Flow
- Mesh get allocates a netlink message, fills version, algorithm, mesh identity, TT version, optional BLA/multicast state, primary hardif identity, and mesh settings, then replies.
- Mesh set checks each optional attribute and updates corresponding atomics or fields. Some changes trigger subsystem side effects: BLA/DAT status update, MTU recalculation under rtnl for fragmentation, gateway TVLV update/reselection, multicast mode/fanout update, and orig interval clamping. It then multicasts a config notification.
- Hardif get/set and dump validate the hard interface belongs to the requested mesh, fill identity and tunables, and notify config listeners on set.
- VLAN get/set uses `BATADV_ATTR_VLANID` to acquire the mesh VLAN object, reads or updates AP isolation, and notifies listeners.
- Throughput meter start validates destination and test time, starts a tp-meter session, returns a cookie, and later `batadv_netlink_tpmeter_notify()` multicasts result attributes.
- `batadv_pre_doit()` resolves required mesh/hardif/VLAN references before command execution and stores them in `info->user_ptr`; `batadv_post_doit()` releases the corresponding references.

## Dependencies
- Uses generic netlink, rtnetlink, net namespaces, netdevice lookup, skb/nla APIs, and kernel permissions flags.
- Integrates with algorithm dumps, BLA, DAT, gateway, hard-interface, log, mesh-interface, multicast, originator, tp-meter, and translation-table modules.
- Relies on UAPI command and attribute identifiers from `uapi/linux/batman_adv.h`.

## Integration Points
- Registered by `main.c` during module initialization and unregistered during module exit.
- Other subsystems expose dump callbacks through this family: routing algorithms, local/global TT, originators, hardif neighbors, gateways, BLA claims/backbones, DAT cache, and multicast flags.
- Userspace config tools interact with this file for mesh and hardif settings, VLAN AP isolation, and throughput measurement.
- Config changes are published to listeners on `BATADV_NL_MCAST_GROUP_CONFIG`; tp-meter results use `BATADV_NL_MCAST_GROUP_TPMETER`.

## Risks
- Attribute validation uses compatibility flags disabling strict validation for operations; command handlers must defensively check required attributes.
- `batadv_pre_doit()` shares `info->user_ptr[1]` between hardif and VLAN and checks flags for mutual exclusion; new commands must not request both.
- Mesh set ignores errors from `batadv_netlink_set_mesh_ap_isolation()`, so missing untagged VLAN state does not abort the full set operation.
- Many settings are atomics updated without broader synchronization; side-effect calls must make eventual subsystem state consistent.
- Netlink dump iteration depends on generation/sequence consistency and correct reference release for mesh/hardif objects.

## Test and Build Signals
- Build should confirm all UAPI attributes and commands match the policy and operation tables.
- Netlink tests should cover missing required ifindexes, invalid mesh ifindex, hardif not enslaved to mesh, absent VLAN, unprivileged allowed get commands, admin-permission set commands, mesh setting side effects, dump continuation state, and multicast notifications.
- Tp-meter tests should validate required attributes, cookie reply, cancel command, and result notification formatting.
