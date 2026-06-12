# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1dbc6a94a145_0001: lines 1-9757
- chunk_9188065ca887_0002: lines 9758-11784

## Synthesized Findings

### chunk_1dbc6a94a145_0001 lines 1-9757

# Chunk Research: chunk_1dbc6a94a145_0001

Source path: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`  
Line range: 1-9757

## Scope

This chunk covers the first 9,757 lines of the Mellanox Spectrum router implementation. It defines most core router state and control paths for RIFs, virtual routers, LPM trees, IP-in-IP tunnel offload, neighbour tracking, nexthop groups, FIB programming, multicast routing hooks, inet address events, and the beginning of netdevice event filtering. The chunk ends inside `mlxsw_sp_router_netdevice_interesting()`, so the netdevice notifier dispatch and router/RIF operation tables continue in later chunks.

## APIs and Entry Points

- Exported or cross-file-visible helpers in this range include `mlxsw_sp_rif_counter_value_get()`, `mlxsw_sp_rif_counter_alloc()`, `mlxsw_sp_rif_counter_free()`, `mlxsw_sp_ipip_dev_ul_tb_id()`, `__mlxsw_sp_ipip_entry_update_tunnel()`, `mlxsw_sp_ipip_entry_demote_tunnel()`, `mlxsw_sp_ipip_demote_tunnel_by_saddr()`, `mlxsw_sp_router_nve_promote_decap()`, `mlxsw_sp_router_nve_demote_decap()`, neighbour accessors such as `mlxsw_sp_rif_neigh_next()`, `mlxsw_sp_neigh_entry_type()`, `mlxsw_sp_neigh_entry_ha()`, `mlxsw_sp_neigh4_entry_dip()`, `mlxsw_sp_neigh6_entry_dip()`, `mlxsw_sp_neigh_counter_get()`, `mlxsw_sp_neigh_ipv6_ignore()`, `mlxsw_sp_neigh_entry_counter_update()`, nexthop accessors such as `mlxsw_sp_nexthop_counter_enable()`, `mlxsw_sp_nexthop_counter_disable()`, `mlxsw_sp_nexthop_counter_get()`, `mlxsw_sp_nexthop_next()`, `mlxsw_sp_nexthop_is_forward()`, `mlxsw_sp_nexthop_ha()`, `mlxsw_sp_nexthop_indexes()`, `mlxsw_sp_nexthop_rif()`, `mlxsw_sp_nexthop_group_has_ipip()`, RIF helpers such as `mlxsw_sp_rif_by_index()`, `mlxsw_sp_rif_index()`, `mlxsw_sp_ipip_lb_rif_index()`, `mlxsw_sp_ipip_lb_ul_rif_id()`, `mlxsw_sp_rif_dev_ifindex()`, `mlxsw_sp_rif_has_dev()`, `mlxsw_sp_rif_dev_is()`, `mlxsw_sp_rif_destroy_by_dev()`, `mlxsw_sp_router_bridge_vlan_add()`, `mlxsw_sp_rif_subport_port()`, `mlxsw_sp_port_vlan_router_leave()`, and `mlxsw_sp_rif_macvlan_del()`.
- Static notifier callbacks and work handlers are central entry points inside the file: `mlxsw_sp_router_netevent_event()`, `mlxsw_sp_nexthop_obj_event()`, `mlxsw_sp_router_fib_event()`, `mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inetaddr_valid_event()`, `mlxsw_sp_inet6addr_event()`, and `mlxsw_sp_inet6addr_valid_event()`.
- Hardware programming is mediated through MLXSW register payload helpers: RIF table `RITR`, RIF counters `RICNT`, LPM allocation/binding `RALTA`/`RALST`/`RALTB`, neighbour table `RAUHT`/`RAUHTD`, adjacency table `RATR`/`RATRAD`, adjacency mass update `RALEU`, and route entries `RALUE`.

## Core Data Model

- `struct mlxsw_sp_crif` represents a router-facing netdevice handle keyed by `struct net_device *`, stored in `router->crif_ht`, and owns a `nexthop_list` plus an optional `rif`. CRIF lifetime is intentionally decoupled from RIF lifetime so nexthops can refer to a device even before or after a RIF exists.
- `struct mlxsw_sp_rif` is the common router interface object: CRIF link, netdevice tracker, neighbour list, FID, MAC, MTU, RIF index and entry count, VR id, operations table, owning `mlxsw_sp`, and ingress/egress counter state. Subtypes include subport RIFs and IPIP loopback RIFs.
- `struct mlxsw_sp_vr` maps a kernel table id to a hardware VR id and contains IPv4/IPv6 FIBs, multicast routing tables, RIF count, and underlay RIF state.
- `struct mlxsw_sp_lpm_tree` tracks hardware LPM tree id, protocol, prefix usage bitmap, and per-prefix reference counts. `router->lpm.proto_trees[]` holds the default currently shared tree per protocol.
- FIB state is split into hashable `mlxsw_sp_fib_node` objects and protocol-specific entries: `mlxsw_sp_fib4_entry` stores `fib_info`, table id, DSCP, and route type; `mlxsw_sp_fib6_entry` stores a list of held `fib6_info` routes for IPv6 multipath.
- Nexthop state is grouped through `mlxsw_sp_nexthop_group` and flexible `mlxsw_sp_nexthop_group_info`. A group can be IPv4 `fib_info`, IPv6 route-list derived, or kernel nexthop object derived. Individual `mlxsw_sp_nexthop` entries track gateway address, ifindex, normalized weight, adjacency entry count, CRIF, neighbour or IPIP entry, offload flags, action, and optional counter.
- Neighbour state is keyed by kernel `struct neighbour *`, stored in `router->neigh_ht`, linked to a RIF and to nexthops that consume it, and can carry a flow counter.

## Control Flow

- Initialization/lifetime within this chunk follows a layered resource model: LPM trees are initialized from device resources, VR slots are allocated from `MAX_VRS`, FIBs bind to LPM trees, RIFs bind to VRs and FIDs, nexthop groups allocate KVDL adjacency space, and FIB entries program RALUE records.
- `mlxsw_sp_lpm_init()` reserves tree id 0 and creates empty IPv4/IPv6 proto trees. Prefix additions in `mlxsw_sp_fib_lpm_tree_link()` may create a new tree with the requested prefix bitmap and replace the tree for every VR currently using the old proto tree.
- VR creation (`mlxsw_sp_vr_create()`) builds IPv4 and IPv6 FIBs and multicast routing tables, then assigns table id. `mlxsw_sp_vr_put()` destroys an unused VR only when no RIFs, unicast FIB nodes, or multicast entries remain.
- IPIP offload tracks overlay devices in `router->ipip_list`. Overlay registration creates an IPIP loopback RIF and records tunnel params if the type-specific ops allow offload. Up/down/change/VRF/MTU events promote or demote decap FIB entries and refresh nexthops. Duplicate tunnel local addresses in the same underlay table are handled by demoting one tunnel because the hardware case is not implemented.
- NVE decap promotion stores a single `router->nve_decap_config`, finds an existing local trap FIB entry, and converts it to `MLXSW_SP_FIB_ENTRY_TYPE_NVE_DECAP`; demotion reverses that route back to trap.
- Neighbour events are queued from netevent context to workqueue context. The worker snapshots MAC and state under neighbour lock, then under router lock creates or updates `mlxsw_sp_neigh_entry`, programs or deletes RAUHT entries, updates `NTF_OFFLOADED`, refreshes dependent nexthop groups, and destroys unused disconnected neighbour entries.
- Periodic neighbour maintenance reads hardware activity dumps through RAUHTD and calls `neigh_event_send()` to keep kernel neighbour state active. Another delayed work probes unresolved nexthops to avoid an offload deadlock where hardware forwarding prevents kernel traffic from resolving the neighbour.
- Nexthop group refresh is the main adjacency state machine. It detects offload changes, allocates/reallocates KVDL adjacency ranges when needed, normalizes weights, writes RATR entries, refreshes kernel offload flags, mass-updates FIB entries with RALEU when an existing adjacency index changes, and falls back to route traps when allocation or programming fails.
- Kernel nexthop object events validate unsupported cases, build or replace `MLXSW_SP_NEXTHOP_GROUP_TYPE_OBJ` groups, handle resilient bucket replacement with optional active-bucket compare-after-write, report per-nexthop hardware statistics, and periodically reports resilient bucket activity to the nexthop core.
- FIB notifier events are copied into work items under RCU/atomic constraints and processed under `router->lock`. IPv4 replace/delete uses `fib_info` refs; IPv6 replace/append/delete holds all sibling `fib6_info` refs; multicast route/VIF events hold cache or netdev refs and run under RTNL plus router lock.
- FIB entry programming chooses RALUE action by `mlxsw_sp_fib_entry_type`: remote routes point at an adjacency index or trap index, local routes point at RIF, trap routes trap to CPU, blackhole/unreachable use local/discard or trap actions, and decap routes program tunnel actions. Hardware flags are refreshed after successful RALUE operations.
- RIF creation (`mlxsw_sp_rif_create()`) obtains a VR, allocates aligned RIF index entries, binds a CRIF, optionally obtains a FID, calls type-specific configure ops, registers the RIF with multicast routing tables, syncs neighbours and nexthops that were waiting for the RIF, enables L3 stats or dpipe counters, and increments RIF occupancy. Destroy reverses that sequence, pushes final L3 stats if needed, and frees CRIFs marked destroyable.
- Inet address events map netdevice topology into RIF create/destroy or subport join/leave: physical ports use default VID, VLAN devices use their VID, LAGs fan out to member ports, bridge masters can create 802.1Q/802.1D style RIFs, and macvlan events add/delete virtual MACs and VRRP IDs on the lower RIF.
- Port/RIF change handling edits MAC profile, RIF register MAC/MTU, FDB state, and multicast RIF MTU. Pre-change address validation rejects a MAC change when a shared profile would require a new MAC profile but the profile table is full.

## State and Synchronization

- `mlxsw_sp->router->lock` serializes most mutable router state: VR/FIB/RIF tables, CRIF and neighbour/nexthop relationships, IPIP list, hardware route programming, and RIF event handling.
- RTNL is acquired in contexts that interact deeply with netdevice state from deferred work, notably IPv6 address work and multicast FIB work. RCU is used for topology reads such as underlay device lookup, VLAN lookup, and lower-port detection.
- Kernel object references are carefully held across asynchronous work: `fib_info_hold()/put()`, `fib6_info_hold()/release()`, `mr_cache_hold()/put()`, `netdev_hold()/put()`, `neigh_clone()/release()`, and `neigh_hold()/release()` in neighbour entries.
- Reference counters guard shared LPM trees, subport RIFs, nexthop counters, nexthop-group VR links, MAC profiles, and the global adjacency trap entry (`router->num_groups`).
- Occupancy accounting uses atomics for `rifs_count`, `rif_mac_profiles_count`, and neighbour update count. ID and index allocation use `gen_pool` for RIF indexes, `idr` for MAC profiles, and `xarray` for shared nexthop object counters.

## Dependencies

- Linux networking core APIs: netdevice notifiers, inet/inet6 address notifiers, fib notifiers, fib rules, nexthop object notifier APIs, multicast route notifiers, neighbour tables, l3mdev/VRF helpers, bridge/VLAN/LAG helpers, macvlan internals, and offload xstats.
- mlxsw core/router dependencies from sibling headers include `spectrum.h`, `core.h`, `reg.h`, `spectrum_cnt.h`, `spectrum_dpipe.h`, `spectrum_ipip.h`, `spectrum_mr.h`, `spectrum_mr_tcam.h`, `spectrum_router.h`, and `spectrum_span.h`.
- Type-specific behavior is delegated to arrays not fully defined in this chunk: `router->ipip_ops_arr[]` for tunnel parsing/config/update/deconfig, `router->rif_ops_arr[]` for RIF setup/configure/deconfigure/FID/FDB callbacks, and device-specific router ops initialized later.
- Hardware resource values are read from `MLXSW_CORE_RES_*` for VR, RIF, LPM tree, and profile limits. KVDL adjacency allocation and counters are delegated to mlxsw core helpers.

## Risks and Invariants

- Error unwinding is dense and order-sensitive. Many creation paths partially program hardware before later steps fail, so regressions can leak KVDL entries, FIB flags, MAC profiles, counters, RIF indexes, neighbour refs, or fib refs.
- LPM tree replacement spans every VR using the old tree. The rollback loop in `mlxsw_sp_vrs_lpm_tree_replace()` is a critical invariant because partial RALTB rebinding would desynchronize software and hardware route lookup.
- RIF migration for IPIP loopback and bridge PVID changes uses a mock CRIF to prevent nexthops and tunnels from being unoffloaded while destroying the old RIF. Changes here can create stale adjacency entries referencing freed RIFs.
- FIB replacement intentionally refuses to let main-table routes replace local-table routes. This preserves local delivery/trap semantics and is easy to break when altering replacement logic.
- IPIP local-address conflict handling intentionally demotes conflicting tunnels rather than programming unsupported hardware state. Later code should not assume all eligible tunnels remain offloaded.
- Nexthop refresh falls back to traps on allocation/programming failures, and hardware offload flags must match this fallback. Any new failure path must update both `offloaded/should_offload` state and kernel flags.
- IPv6 multipath stores several `fib6_info` objects in one FIB entry. Append/delete paths update the nexthop group rather than recreating the whole route unless all nexthops are removed.
- Neighbour handling relies on future notifications if state changes after lock release. Missed reference or state updates can leave stale MACs programmed in RAUHT or nexthops stuck trapped.
- Offload xstats notification is deferred because collecting notification payload re-enters notifier paths and would deadlock on `router->lock`.
- The chunk ends inside a function body, so any analysis of netdevice registration/unregistration, router port events, VRF join/leave replay, and final init/fini must be completed from later chunks.

## Unresolved Cross-Chunk References

- `mlxsw_sp_router_netdevice_interesting()` is truncated at line 9757. Its return expression and all call sites in the netdevice notifier path continue in the next chunk.
- CRIF registration/unregistration, netdevice notifier dispatch, offload xstats command handling, router port/VRF join-leave replay, lag enslave/deslave replay, and RIF ops tables are referenced by this chunk but defined after this line range.
- Type-specific RIF operation implementations for subport, FID, VLAN, IPIP loopback, underlay RIFs, RIF table init/fini, IPIP init/fini, multipath hash init/fini, DSCP init, router init/fini, and exported router ops continue later.
- Several helpers are called but defined outside this file or later in this file: `mlxsw_sp_rif_fdb_op()`, `mlxsw_sp_port_*` helpers, `mlxsw_sp_fid_*` helpers, multicast router functions, IPIP ops implementations, parsing-depth helpers, KVDL and counter allocators, span respin, and global router initialization.
- Final notifier registration order, teardown order, and cleanup guarantees cannot be proven from this chunk alone because `mlxsw_sp_router_init()` and `mlxsw_sp_router_fini()` are outside the requested range.


### chunk_9188065ca887_0002 lines 9758-11784

# Chunk Research: chunk_9188065ca887_0002

Source path: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.c`
Line range: 9758-11784

## Scope

This chunk is the final slice of `spectrum_router.c`. It starts inside `mlxsw_sp_router_netdevice_interesting()` and then covers router-facing netdevice notifier handling, LAG replay helpers, RIF operation implementations for subport/FID/VLAN/IPIP loopback types, underlay RIF allocation, RIF table initialization, IPIP initialization, multipath hash hardware programming, DSCP priority programming, router global enable/disable, fallback loopback RIF setup, Spectrum-1/Spectrum-2 router operation selection, and the top-level `mlxsw_sp_router_init()` / `mlxsw_sp_router_fini()` lifecycle.

The chunk contains several externally visible symbols within this translation unit: `mlxsw_sp_netdevice_enslavement_replay()`, `mlxsw_sp_netdevice_deslavement_replay()`, `mlxsw_sp_router_port_join_lag()`, `mlxsw_sp_router_port_leave_lag()`, `mlxsw_sp_router_port()`, `mlxsw_sp_router_ul_rif_get()`, `mlxsw_sp_router_ul_rif_put()`, `mlxsw_sp1_router_ops`, `mlxsw_sp2_router_ops`, `mlxsw_sp_router_init()`, and `mlxsw_sp_router_fini()`.

## APIs And Data Defined

- CRIF registration APIs in lines 9762-9837 allocate, insert, remove, and free `struct mlxsw_sp_crif` entries for netdevices that the router tracks. Unregister removes the CRIF from the rhashtable, finalizes all nexthop types hanging off `crif->nexthop_list`, and either marks the CRIF destroyable when a RIF still references it or frees it immediately.
- Netdevice notifier dispatch in lines 9839-10004 classifies offload xstats events, router port MTU/MAC events, and VRF upper-device events. It routes L3 offload statistics commands to RIF stats helpers, routes `NETDEV_CHANGEMTU` / `NETDEV_CHANGEADDR` / `NETDEV_PRE_CHANGEADDR` to router port handlers, and recreates or destroys a RIF when an L3 device joins or leaves a VRF.
- Enslavement/deslavement replay helpers in lines 10006-10114 replay `NETDEV_UP` address processing over an upper device and its uppers, rolling back successfully replayed devices on error. The context tracks `done`, `extack`, and whether replay is happening during deslavement.
- LAG router join/leave APIs in lines 10116-10231 route a physical port VLAN into an existing LAG router setup. Join first handles default VID, then each VLAN upper of the LAG, and unwinds only the VLANs already joined if a later join fails. Public join/leave wrappers serialize through `router->lock`.
- `mlxsw_sp_router_netdevice_event()` in lines 10233-10276 is the netdevice notifier callback registered later by router init. It acquires `router->lock`, handles CRIF creation on `NETDEV_REGISTER`, delegates IPIP overlay/underlay, router, VRF, and xstats events, handles CRIF teardown on `NETDEV_UNREGISTER`, and returns `notifier_from_errno(err)`.
- Macvlan replay/flush helpers in lines 10278-10336 add router FDB entries for upper macvlan devices during RIF configuration and remove those entries during cleanup. These helpers walk all upper devices under the netdevice hierarchy and filter on `netif_is_macvlan()`.
- RIF operation tables are defined for subport, FID, VLAN, and IPIP loopback RIFs. `mlxsw_sp_rif_subport_ops`, `mlxsw_sp_rif_fid_ops`, `mlxsw_sp1_rif_vlan_ops`, `mlxsw_sp2_rif_vlan_ops`, `mlxsw_sp1_rif_ipip_lb_ops`, and `mlxsw_sp2_rif_ipip_lb_ops` populate the `struct mlxsw_sp_rif_ops` hooks consumed by earlier generic RIF creation code.
- Spectrum-1 and Spectrum-2 RIF ops arrays in lines 10818-10823 and 11019-11024 select the generation-specific VLAN and IPIP loopback operations while sharing subport and FID operations.
- Underlay RIF management in lines 10825-10969 creates generic loopback RIFs for IPIP underlay use, stores them in `router->rifs`, tracks `router->rifs_count`, references the owning VR, and exposes locked get/put wrappers for other mlxsw modules.
- RIF resource initialization in lines 11026-11113 allocates the router RIF pointer array, creates a `gen_pool` for RIF index allocation, initializes the MAC profile `idr`, initializes occupancy counters, and registers devlink resource occupancy callbacks.
- IPIP initialization in lines 11115-11155 programs the TIGCR register and initializes ECN encapsulation/decapsulation state. Spectrum-1 and Spectrum-2 initialization functions select different IPIP operation arrays before using the common IPIP init path.
- Multipath hash support in lines 11170-11460 is conditional on `CONFIG_IP_ROUTE_MULTIPATH`. It builds a `mlxsw_sp_mp_hash_config` from IPv4 and IPv6 sysctls, packs RECR2 header/field enable bits, optionally raises parsing depth for inner IPv6/custom inner fields, writes the hardware RECR2 register, and has a no-op fallback when multipath support is not built.
- Router lifecycle APIs in lines 11462-11784 program DSCP priority mapping, enable/disable router global configuration through RGCR, create a fallback loopback CRIF/RIF for blackhole nexthops, select Spectrum-1/Spectrum-2 router ops, perform staged initialization, register all notifiers, and tear everything down in the reverse order.

## Control Flow

The primary event path is netdevice notification. `mlxsw_sp_router_netdevice_event()` serializes every netdevice event under `router->lock`. Registration first attempts CRIF creation for interesting devices; unregister always runs after event-specific handling so CRIF removal can clean up nexthops tied to the device. Between those endpoints, the dispatcher prioritizes L3 offload xstats, then IPIP overlay and underlay handlers, then ordinary router port MTU/MAC change handlers, then VRF upper-device changes.

The RIF configuration paths follow a common enable-and-unwind pattern. Subport, FID, and VLAN configure functions acquire a MAC profile, program a RITR entry, enable flood delivery to the router port where applicable, replay macvlan addresses, add the RIF MAC to the FDB, and bind the FID to the RIF. Every error label undoes only the steps that already succeeded, in reverse order. Deconfigure paths mirror this sequence by unbinding the FID, deleting FDB entries, flushing macvlan entries, disabling flooding, disabling the RITR entry, and dropping the MAC profile.

IPIP loopback control flow differs by ASIC generation. Spectrum-1 loopback RIF configuration obtains the underlay VR by table ID and programs the IPIP loopback operation with the underlay VR ID and a zero underlay RIF. Spectrum-2 obtains a separately allocated generic underlay RIF, then programs the IPIP loopback operation with that RIF index. The corresponding deconfigure paths decrement either the VR RIF count or the underlay RIF reference count.

Router initialization is a long staged constructor. It allocates `struct mlxsw_sp_router`, assigns ASIC-specific operation tables, initializes list/work state, enables global router hardware, initializes IPIP, CRIF/RIF/nexthop hash tables and resources, initializes LPM/multicast routing/VRs/loopback RIF/neighbour handling, programs multipath hash and DSCP state, and finally registers address, validator, netevent, netdevice, nexthop, and FIB notifiers. Each `goto` label unwinds one completed stage. `mlxsw_sp_router_fini()` assumes full successful initialization and performs the inverse sequence directly.

## State And Data Effects

- `router->crif_ht` maps interesting netdevices to CRIFs. CRIFs carry `nexthop_list`, `rif`, and `can_destroy` state that coordinates netdevice lifetime with RIF lifetime.
- `router->lock` is the visible serialization primitive for netdevice notifications, public LAG join/leave, and public underlay RIF get/put wrappers. Many helpers in this chunk assume the caller already holds this lock.
- RIF state is stored in `router->rifs[rif_index]`, `router->rifs_table`, `router->rifs_count`, `router->rif_mac_profiles_idr`, and `router->rif_mac_profiles_count`. Init/fini warns if RIFs or MAC profiles remain at teardown.
- FID/RIF configuration mutates hardware and software state: RITR router interface entries, FID flood lists for multicast and broadcast, FID-to-RIF binding, FDB entries for the RIF MAC and macvlan MACs, and RIF MAC profile references.
- Underlay RIF state is shared through `vr->ul_rif`, `vr->ul_rif_refcnt`, and `vr->rif_count`. `mlxsw_sp_ul_rif_get()` increments an existing refcount when possible or creates a new RIF and sets the refcount to one.
- Multipath hash state is reflected in `router->inc_parsing_depth` and in hardware RECR2 configuration. If inner hashing requires deeper parsing, parsing depth is incremented before the register write and restored on write failure or finalization.
- Hardware registers touched in this range include RITR for multiple RIF types, TIGCR for IPIP tunnel global config, RECR2 for ECMP hash fields, RDPM for DSCP-to-priority mapping, and RGCR for global router configuration.
- Notifier registration state is stored in `router->inetaddr_nb`, `router->inet6addr_nb`, validator notifier blocks, `router->netevent_nb`, `router->netdevice_nb`, `router->nexthop_nb`, and `router->fib_nb`.

## Dependencies

- Linux networking APIs: netdevice notifier events, VRF/L3 master checks, LAG and bridge master checks, VLAN helpers, `netdev_walk_all_upper_dev_rcu()`, `netdev_for_each_upper_dev_rcu()`, `netif_is_macvlan()`, `netif_is_macvlan_port()`, bridge FDB lookup, switchdev FDB notifications, FIB/nexthop/netevent/address notifier registration, RT tables, and IPv4/IPv6 multipath hash sysctls.
- mlxsw router internals outside this chunk: CRIF allocation/lookup/insert/remove/free, generic RIF allocation/free/index management, RIF MAC profile management, RIF FDB operations, RIF address event handling, RIF lookup by device/index, `mlxsw_sp_rif_should_config()`, router port change/pre-change handlers, IPIP overlay/underlay event handlers, IPIP ECN init, IPIP loopback operations, nexthop type finalization, LPM/multicast/VR/neighbour initialization, and FIB flush/event handlers.
- mlxsw hardware register helpers: `mlxsw_reg_ritr_*`, `mlxsw_reg_tigcr_pack()`, `mlxsw_reg_recr2_*`, `mlxsw_reg_rdpm_pack()`, `mlxsw_reg_rgcr_*`, and `mlxsw_reg_write()`.
- mlxsw core/resource/devlink dependencies: `MLXSW_CORE_RES_VALID()`, `MLXSW_CORE_RES_GET()`, `mlxsw_core_max_ports()`, `mlxsw_core_flush_owq()`, devlink resource occupancy registration, `priv_to_devlink()`, and the ordered workqueue used by router notifications.
- Kernel allocator and container infrastructure: `kzalloc_obj()`, `kzalloc_objs()`, `rhashtable_init()/destroy()`, `gen_pool_create()/add()/destroy()`, `idr_init()/destroy()`, atomics, refcounts, mutexes, lists, delayed work, bitmaps, and `jhash()`.
- ASIC-specific globals defined elsewhere or earlier in the file: `mlxsw_sp1_adj_grp_size_ranges`, `mlxsw_sp2_adj_grp_size_ranges`, `mlxsw_sp1_ipip_ops_arr`, `mlxsw_sp2_ipip_ops_arr`, and the RIF/IPIP type enums declared outside this chunk.

## Risks And Invariants

- The notifier dispatch order is semantically important. IPIP devices are intercepted before generic router/VRF processing, and unregister cleanup runs after event handling. Reordering can leave stale CRIF/RIF/nexthop state or send an event to the wrong subsystem.
- CRIF unregister has a deferred-free invariant: if `crif->rif` is still present, only `can_destroy` is set. RIF teardown must later observe this and free the CRIF; otherwise netdevice unregister can leak CRIF memory or leave stale nexthop references.
- `mlxsw_sp_router_replay_inetaddr_up()` skips when `!crif || crif->rif`, then calls `mlxsw_sp_rif_should_config(crif->rif, ...)`. Within this chunk that appears to pass NULL to a RIF predicate after requiring `crif->rif` to be absent. This may depend on behavior visible in earlier chunks or may be a real inverted-condition risk; it should be reconciled with the definition of `mlxsw_sp_rif_should_config()` and the surrounding address replay logic.
- RIF configure error unwinds must remain exact. Missing one unwind step can leak MAC profile refs, leave router-port flooding enabled, leave macvlan or RIF MAC FDB entries installed, or leave FID-to-RIF bindings inconsistent with hardware RITR state.
- Underlay RIF get/put assumes balanced callers and valid indices. Public put warns on a missing `router->rifs[ul_rif_index]`, but double puts or stale indices can still corrupt the VR/RIF reference model if callers outside this chunk break the contract.
- Multipath hash parsing-depth adjustment has a two-phase invariant: parsing depth is changed before RECR2 is written and must be rolled back if the register write fails. Future changes that add new error exits after depth adjustment must preserve rollback.
- `mlxsw_sp_ipips_init()` returns immediately if ECN decap init fails after ECN encap init succeeds; this chunk does not show a matching partial cleanup path. That may be safe if the ECN init helpers are idempotent/static, but it is an unresolved lifecycle risk from this view.
- Router init and fini orders are coupled. Any new stage added to `mlxsw_sp_router_init()` needs a matching error label and a matching full-fini action in the right relative position, especially before notifier registration where asynchronous callbacks become possible.
- Several fini paths ignore register write errors by design, including RGCR disable and RIF/IPIP loopback disable calls. This is common for teardown, but it means failed hardware cleanup can only be detected by later warnings or device reset behavior.

## Unresolved Cross-Chunk References

- The chunk starts inside `mlxsw_sp_router_netdevice_interesting()`. Lines 9741-9757 define the function header and the first checks for LAG, bridge, mlxsw port, IPIP overlay, L3 master, and VLAN detection; this chunk only contains the final return expression for VLAN real-device checks.
- The definitions of `struct mlxsw_sp_rif_ops`, `struct mlxsw_sp_router_ops`, `struct mlxsw_sp_router`, `struct mlxsw_sp_crif`, and the RIF/IPIP enums are earlier in the file or in headers. This chunk shows operation table instances but not the full contract for every hook.
- The generic RIF creation/destruction path that consumes the `struct mlxsw_sp_rif_ops` tables is outside this chunk. That code determines when `.setup`, `.configure`, `.deconfigure`, `.fid_get`, and `.fdb_del` are called and what locks are held.
- Address-event logic is mostly outside this chunk. `__mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inetaddr_event()`, `mlxsw_sp_inet6addr_event()`, validator callbacks, and `mlxsw_sp_rif_should_config()` need to be read with lines 10013-10114 to confirm the replay behavior and the possible NULL-RIF condition.
- IPIP overlay/underlay event handlers and `mlxsw_sp_rif_ipip_lb_op()` are outside this range. This chunk shows how IPIP RIF ops are selected and called, but not how tunnel devices map to loopback configuration or how underlay table IDs are computed.
- `mlxsw_sp_nh_grp_activity_work`, nexthop hash-table parameters, nexthop notifier handling, LPM, multicast routing, VR, neighbour, and FIB event internals are outside this chunk. Router init wires them together, but their behavior and teardown invariants require earlier chunks.
- There are no lines after 11784 in this file. This chunk includes the file tail, so all forward references are to symbols defined in earlier chunks or other source/header files rather than to later code in this file.

