# Research: sources/linux/net/bridge/br_mdb.c

## Purpose
`br_mdb.c` implements multicast database (MDB) rtnetlink support for bridge multicast snooping. It dumps MDB and multicast router state, sends notifications, validates and applies add/delete/flush/get requests, and handles source-filtered multicast membership state.

## Important APIs and Data Structures
- Dump/fill APIs: `br_mdb_dump()`, `br_rports_size()`, `br_rports_fill_info()`, `br_mdb_notify()`, `br_mdb_flag_change_notify()`, and `br_rtr_notify()`.
- Mutation APIs: `br_mdb_add()`, `br_mdb_del()`, `br_mdb_del_bulk()`, and `br_mdb_get()`.
- Internal configuration is collected in `struct br_mdb_config`; flush matching uses `struct br_mdb_flush_desc`.
- MDB state revolves around `struct net_bridge_mdb_entry`, `struct net_bridge_port_group`, `struct net_bridge_group_src`, `struct br_ip`, and user ABI `struct br_mdb_entry`.
- Netlink policies validate `MDBE_ATTR_SOURCE`, `MDBE_ATTR_GROUP_MODE`, `MDBE_ATTR_SRC_LIST`, `MDBE_ATTR_RTPROT`, and flush/get attributes.

## Control Flow
- Dumping starts in `br_mdb_dump()`, creates an `RTM_GETMDB` message, fills MDB entries through `br_mdb_fill_info()`, and appends router-port state via `br_rports_fill_info()`.
- Add/delete/get requests are normalized by `br_mdb_config_init()` and optional nested attribute parsing. It validates bridge running state, multicast enablement, port ownership, group/source address validity, filter mode, source list constraints, and protocol.
- `br_mdb_add()` rejects invalid host joins and non-permanent L2 entries, expands to all configured VLANs when VLAN filtering is enabled and no VID is provided, and then calls `__br_mdb_add()` under `br->multicast_lock`.
- `br_mdb_add_group()` creates or finds the multicast group, then handles host joins, `(*,G)` entries, `(S,G)` entries, permanent flags, source lists, and filter mode.
- Delete and bulk flush paths remove host joins or port groups under `br->multicast_lock`, optionally filtering by ifindex, VID, route protocol, and permanent state.
- `br_mdb_get()` holds the multicast lock across reply size calculation and message fill to keep the returned entry stable.

## Dependencies
- Depends on bridge multicast internals such as `br_multicast_new_group()`, `br_multicast_new_port_group()`, `br_multicast_host_join()`, `br_multicast_host_leave()`, `br_multicast_del_pg()`, source-list helpers, and router-port lists.
- Uses VLAN context selection for multicast VLAN snooping, IPv4/IPv6 address validation, rtnetlink message construction, switchdev MDB notifications, timers, RCU traversal, and `br->multicast_lock`.

## Integration Points
- `br_input.c` and `br_forward.c` consume MDB state for multicast forwarding decisions.
- Switchdev drivers receive `br_switchdev_mdb_notify()` updates when MDB entries change.
- Netlink control planes use these handlers to manage and inspect multicast membership and router state.
- VLAN multicast contexts are selected when `BROPT_MCAST_VLAN_SNOOPING_ENABLED` is active.

## Risks
- Source-filtered multicast has multiple coupled states: `(*,G)`, `(S,G)`, include/exclude mode, source timers, blocked flags, and generated forwarding entries.
- The code mutates `cfg.entry->vid` during VLAN expansion, so future changes must avoid leaking modified state across iterations.
- Reply sizing must match fill logic exactly or netlink dumps can fail with `-EMSGSIZE`.
- Multicast lock coverage is necessary because timers and protocol processing can mutate MDB entries concurrently.
- IPv6 behavior is conditional on `CONFIG_IPV6`; source attribute sizes vary by protocol.

## Test and Build Signals
- Test `bridge mdb add/del/show/get/flush` for host joins, port joins, permanent and temporary entries, L2 entries, VLAN-scoped entries, `(*,G)` and `(S,G)` groups, include/exclude source lists, router-port notifications, and route protocol filtering.
- Validate netlink dump pagination via callback args and message-size paths.
- Build with and without IPv6 and switchdev to cover conditional paths.
