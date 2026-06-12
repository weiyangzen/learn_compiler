# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.c

## Purpose
This file registers Spectrum devlink DPIPE headers and tables that describe router-related pipeline state. It exposes ERIF, IPv4 host, IPv6 host, and adjacency tables, including match/action metadata, entry dumps, table sizes, optional counters, and resource associations.

## Important APIs and Data Structures
The public lifecycle APIs are `mlxsw_sp_dpipe_init()` and `mlxsw_sp_dpipe_fini()`. Static DPIPE metadata includes `mlxsw_sp_dpipe_fields_metadata`, `mlxsw_sp_dpipe_header_metadata`, and `mlxsw_sp_dpipe_headers`, combined with generic Ethernet, IPv4, and IPv6 devlink headers.

Each table is represented by `struct devlink_dpipe_table_ops`: `mlxsw_sp_erif_ops`, `mlxsw_sp_host4_ops`, `mlxsw_sp_host6_ops`, and `mlxsw_sp_dpipe_table_adj_ops`. Internal enums define table-specific match/action slots for host and adjacency entries. Entry construction uses `struct devlink_dpipe_entry`, `struct devlink_dpipe_match`, `struct devlink_dpipe_action`, and `struct devlink_dpipe_value`.

## Control Flow
Initialization registers headers first, then tables in order: ERIF, host4, host6, and adjacency. Host tables also bind to KVD hash resources; adjacency binds to the KVD linear resource. Failure unwinds previously registered tables and headers in reverse order. Fini unregisters all tables and headers in reverse order.

ERIF dumps iterate RIF indexes under `router->lock`, skip absent RIFs and RIFs without devices, fill ERIF-port match and L3-forward action, and optionally read egress RIF counters. Host dumps iterate all RIFs and neighbor entries under the router lock, filter by AF_INET or AF_INET6, skip ignored IPv6 neighbors, fill RIF and destination-IP matches plus destination-MAC action, and append entries in chunks sized by the netlink dump context. Adjacency dumps iterate forwarding nexthops without IP-in-IP groups, fill adjacency index/size/hash matches and destination-MAC/ERIF actions, and optionally report nexthop counters.

Counter update callbacks allocate/free or enable/disable counters on existing RIFs, neighbor entries, or nexthops. Table size callbacks count the same objects used by dumps while holding the router lock where needed.

## Dependencies
The file depends on devlink DPIPE APIs, `spectrum.h`, `spectrum_dpipe.h`, and `spectrum_router.h`. It calls router/RIF/neigh/nexthop helpers for object iteration, indexes, device ifindex mappings, MAC and IP data, counter access, and nexthop hardware updates. It also uses KVD resource constants for table resource accounting.

## Integration Points
Devlink invokes the registered table ops for `devlink dpipe` introspection and counter toggling. Router code supplies the object model being exposed: RIFs feed ERIF entries, neighbor tables feed host entries, and nexthop groups feed adjacency entries. Counter allocation integrates with RIF, neighbor, and nexthop counter-management paths.

## Risks
Entry preparation allocates several value buffers; error paths rely on `devlink_dpipe_entry_clear()` but some early allocation failures in helper functions can return before all partially allocated values are attached or cleared. Dump restart logic must keep skip counters consistent when an entry append returns `-EMSGSIZE`. Counter enable for adjacency updates hardware nexthop entries and must correctly unwind already-enabled counters on failure.

The provided source snapshot contains suspicious duplicate or malformed lines, including a repeated `devlink_dpipe_match_put()` in host match dumping, a duplicated `continue` in host size counting, a duplicated local declaration in adjacency fill, and formatting around an opening brace. These should be build-checked before relying on this snapshot.

## Test and Build Signals
Build should catch malformed declarations and duplicate locals. Runtime signals include successful `devlink dpipe table show/dump` for `mlxsw_erif`, `mlxsw_host4`, `mlxsw_host6`, and `mlxsw_adj`; table sizes matching router object counts; counters toggling without leaks; and dumps completing across small netlink buffers without duplicate or skipped entries.
