# Research: sources/linux/net/bridge/br_multicast.c

## Purpose

`br_multicast.c` implements Linux bridge multicast snooping for IPv4 IGMP and IPv6 MLD. It owns MDB lookup and lifetime management, host and port group membership state, source-specific multicast handling, querier election and query generation, multicast router discovery, VLAN multicast contexts, switchdev notifications, exported adjacency/querier/router helpers, and per-bridge/per-port multicast statistics.

The file is the main bridge multicast state machine. It translates received IGMP/MLD packets into bridge MDB entries and port groups, maintains timers for membership expiry and retransmission, and decides whether multicast packets should be forwarded normally, treated as router-only traffic, or associated with snooped membership state.

## Important APIs/Data Structures

- `struct br_ip`: canonical multicast key. It carries protocol, destination group, optional source, and VLAN ID. The file uses it for both `*,G` and `S,G` MDB lookups.
- `struct net_bridge_mdb_entry`: per-group MDB entry stored in `br->mdb_hash_tbl` and `br->mdb_list`; tracks bridge host membership, port groups, timer, and GC hook.
- `struct net_bridge_port_group`: per-port membership for a group; stores filter mode, source list, EHT trees, timers, flags, and `sg_port_tbl` hash node for `S,G,port`.
- `struct net_bridge_group_src`: source entry under a port group, with timer and state flags such as `BR_SGRP_F_INSTALLED`, `BR_SGRP_F_SEND`, `BR_SGRP_F_DELETE`, and `BR_SGRP_F_USER_ADDED`.
- `struct net_bridge_mcast` and `struct net_bridge_mcast_port`: bridge, VLAN, port, and port-VLAN multicast contexts. They carry IGMP/MLD version, router mode, query intervals, querier state, router lists, and timers.
- `br_mdb_rht_params` and `br_sg_port_rht_params`: rhashtable definitions for group lookup and source/group/port lookup.
- Entry construction and deletion APIs include `br_multicast_new_group`, `br_multicast_new_port_group`, `br_multicast_new_group_src`, `br_multicast_del_pg`, `br_multicast_del_group_src`, and `br_multicast_del_mdb_entry`.
- Receive/config APIs exposed to the rest of bridge code include `br_multicast_rcv`, `br_multicast_init`, `br_multicast_open`, `br_multicast_stop`, `br_multicast_dev_del`, `br_multicast_toggle`, `br_multicast_toggle_vlan_snooping`, and router/querier setters.
- Exported helpers include `br_multicast_enabled`, `br_multicast_router`, `br_multicast_list_adjacent`, `br_multicast_has_querier_anywhere`, `br_multicast_has_querier_adjacent`, and `br_multicast_has_router_adjacent`.

## Control Flow

MDB lookup starts in `br_mdb_entry_skb_get`, which builds a `br_ip` key from packet protocol, group destination, source when IGMPv3/MLDv2 source lookup is enabled, and VLAN ID. Unknown non-IP multicast falls back to an L2 MAC key.

Membership creation flows through `br_ip4_multicast_add_group` or `br_ip6_multicast_add_group`, then `br_multicast_add_group`, then `__br_multicast_add_group`. That path validates context state, creates or reuses an MDB entry, marks bridge-local host membership when there is no port context, or inserts a sorted per-port group when the packet came from a bridge port.

Source-specific state is maintained by the IGMPv3/MLDv2 state machine helpers. Report handlers parse records, locate the MDB and port group, then dispatch to handlers for INCLUDE/EXCLUDE and ALLOW/BLOCK/TO_IN/TO_EX transitions. These handlers update `src_list`, timers, port group filter mode, EHT state through `br_multicast_eht_handle`, and MDB notifications.

`*,G` and `S,G` forwarding is coupled by helpers such as `br_multicast_fwd_src_add`, `br_multicast_fwd_src_remove`, `br_multicast_sg_add_exclude_ports`, and `br_multicast_star_g_handle_mode`. When a `*,G` port enters EXCLUDE mode, the file may install synthetic `S,G` port groups with `MDB_PG_FLAGS_STAR_EXCL` so replication includes excluded-source semantics.

Packet receive enters at `br_multicast_rcv`. It resets bridge input multicast flags, optionally switches to VLAN-specific contexts, then dispatches to IPv4 or IPv6 receive paths. The IPv4 path uses `ip_mc_check_igmp`; the IPv6 path uses `ipv6_mc_check_mld`. Reports add or update groups, queries adjust timers and querier/router state, leaves trigger last-member queries or fast leave deletion, and non-control multicast may set `mrouters_only`.

Query generation starts from own-query timers, querier enable paths, leave handling, or retransmit timers. `br_multicast_alloc_query` dispatches to IPv4 or IPv6 packet builders, which craft Ethernet/IP/IGMP or Ethernet/IPv6/HBH/MLD packets and then transmit through `NF_HOOK(... NF_BR_LOCAL_OUT ...)` for port queries or inject locally through `netif_rx` for bridge queries.

Lifetime is timer and workqueue based. Timer callbacks run under `br->multicast_lock`, unlink expired MDB entries, port groups, sources, EHT entries, router entries, and own/other querier state. Actual freeing is deferred through `br->mcast_gc_list` and `br->mcast_gc_work`, with RCU freeing for objects reachable from readers.

VLAN control paths toggle between global bridge multicast context and per-VLAN bridge/port contexts. `br_multicast_toggle_vlan_snooping` stops non-VLAN contexts, toggles port contexts, and enables or disables VLAN contexts according to VLAN flags and bridge state.

## Dependencies

The file depends heavily on bridge internals from `br_private.h` and EHT declarations from `br_private_mcast_eht.h`. It uses kernel rhashtable, RCU lists, hlist/rbtree-linked structures, spin locks, timers, workqueues, switchdev attributes, netlink MDB notifications, IPv4 IGMP helpers, IPv6 MLD helpers when `CONFIG_IPV6` is enabled, and bridge VLAN helpers when VLAN filtering is enabled.

External networking dependencies include `ip_mc_check_igmp`, `ipv6_mc_check_mld`, `NF_HOOK`, `br_dev_queue_push_xmit`, `netif_rx`, `switchdev_port_attr_set`, `br_mdb_notify`, `br_rtr_notify`, address helpers, checksum helpers, and per-CPU `u64_stats` primitives.

## Integration Points

- Bridge receive path calls `br_multicast_rcv` before normal forwarding decisions consume `BR_INPUT_SKB_CB(skb)->igmp` and `mrouters_only`.
- Bridge MDB and netlink code consume MDB entries, port groups, notifications, and dump helpers.
- VLAN bridge code initializes and toggles multicast contexts and routes packets to VLAN-specific contexts.
- Switchdev offload is notified about multicast disabled state and router state through `SWITCHDEV_ATTR_ID_BRIDGE_MC_DISABLED`, `SWITCHDEV_ATTR_ID_BRIDGE_MROUTER`, and `SWITCHDEV_ATTR_ID_PORT_MROUTER`.
- The EHT companion file is called for explicit host tracking on source-filtering reports and is cleaned during port-group deletion.
- Netfilter bridge local-out hooks see generated IGMP/MLD query packets.
- Other kernel modules can use exported adjacency, querier, router, and enabled-state helpers.

## Risks

Concurrency is the main risk. Many objects are visible through RCU while mutation requires `br->multicast_lock`; timer callbacks, VLAN context switches, and GC work must preserve object lifetime and avoid use-after-free. The source/group interaction is also subtle: incorrect `*,G` to `S,G` propagation can silently produce wrong multicast replication.

Limits and allocation failures must remain consistent. The file enforces bridge hash maximums, per-port group maximums, source-entry limits, and EHT limits; failure paths must roll back counters and hash insertions. Packet construction must stay within bridge and port MTUs, and malformed IGMP/MLD packets must not advance parser offsets beyond pulled data.

VLAN multicast snooping adds context ambiguity. Helpers such as `br_multicast_pg_to_port_ctx` explicitly warn that context lookup is only safe for read-oriented timer use because VLAN snooping can change.

Protocol-version differences are fragile. IGMPv2/MLDv1 use EXCLUDE-like behavior and group timers, while IGMPv3/MLDv2 use source records. Changes to the state table can break fast leave, retransmission, or router-only forwarding.

## Test/Build Signals

Build coverage should include bridge multicast, VLAN filtering, IPv6 enabled and disabled, switchdev-capable configurations, and netfilter bridge local-out availability. Useful compile-time signals are warnings around `CONFIG_IPV6`, `CONFIG_BRIDGE_VLAN_FILTERING`, timer APIs, RCU annotations, and rhashtable key sizes.

Runtime signals include MDB add/delete notifications, router notifications, generated IGMP/MLD queries, `mcast_stats` counters, parse error counters, and tracepoint `trace_br_mdb_full`. Functional tests should exercise IGMPv2 joins/leaves, IGMPv3 source transitions, MLDv1/MLDv2 equivalents, fast leave with EHT enabled, VLAN snooping toggles, per-port group limits, querier election, router discovery from queries/PIM/MRD, and bridge teardown with pending timers.
