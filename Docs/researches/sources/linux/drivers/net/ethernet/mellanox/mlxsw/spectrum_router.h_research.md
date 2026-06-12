# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.h

## Purpose
This header is the public router-facing contract for the mlxsw Spectrum driver. It exposes the core router state container, RIF/IPIP/neighbour/nexthop accessors, counter helpers, and bridge/LAG replay hooks used by other Spectrum modules without exposing router implementation internals from `spectrum_router.c`.

## Important APIs/Data Structures
`struct mlxsw_sp_router` is the central state object. It owns RIF tables, virtual routers, neighbour and nexthop hash tables, LPM trees, delayed work for neighbour and nexthop activity, notifier blocks for FIB/netdevice/address events, IP-in-IP operation arrays, NVE decap configuration, router-wide mutex protection, loopback CRIF state, adjacency group sizing, and trap/parse-depth flags. `struct mlxsw_sp_router_nve_decap` captures underlay table, tunnel index, protocol, source address, and validity for NVE decapsulation. `struct mlxsw_sp_rif_ipip_lb_config` describes loopback IPIP RIF programming, while `enum mlxsw_sp_rif_counter_dir` distinguishes ingress and egress RIF counters.

The exported functions cover RIF lookup and device identity, RIF counter allocation/free/read, neighbour iteration and address extraction, neighbour/nexthop counters, IPIP tunnel update/demotion, nexthop iteration and hardware adjacency indexes, ECN init, bridge VLAN router integration, LAG join/leave replay, and netdevice enslavement/deslavement replay. The inline `mlxsw_sp_l3addr_eq()` compares the whole `union mlxsw_sp_l3addr` by memory.

## Control Flow
The file itself has no runtime control flow beyond the inline address comparison and iterator macros. Its declarations show expected flows: callers obtain RIFs and neighbours from router-owned tables, iterate neighbours/nexthops with `*_for_each` macros, manipulate counters before reading them, and call bridge/LAG replay helpers when switchdev topology changes need router state synchronized.

## Dependencies
It includes `spectrum.h` and `reg.h`, so the declarations depend on Spectrum device, port, L3 address, RIF, IPIP, and register enum types. It also relies on Linux facilities referenced through those headers: `rhashtable`, `idr`, `gen_pool`, `list_head`, notifier blocks, delayed work, mutexes, atomics, and refcounts.

## Integration Points
Switchdev code calls router hooks such as `mlxsw_sp_router_bridge_vlan_add()` and netdevice replay helpers when bridge VLANs, bridge RIFs, or LAG membership change. Tunnel and span paths use the L3 address helpers and IPIP underlay device utilities. Trap and FDB code can use router-related trap indexes and RIF FDB operations through adjacent Spectrum interfaces.

## Risks
The header exposes large, shared router state, so lifetime and locking discipline are critical. Several structures combine async work, notifier callbacks, and hardware resources; misuse outside the router lock or RTNL context can race against teardown. `mlxsw_sp_l3addr_eq()` compares the full union, so callers must ensure unused bytes are consistently initialized. The genalloc offset comment highlights that zero is reserved as an allocation failure sentinel.

## Test/Build Signals
Build coverage comes from compiling modules that include this header, especially `spectrum_router.c`, switchdev, span, and tunnel code. Runtime signals include successful router initialization, bridge/LAG enslave replay, neighbour/nexthop counter reads, IPIP ECN setup, and absence of notifier or delayed-work teardown warnings.
