# Research: sources/linux/drivers/net/ethernet/sfc/tc_encap_actions.c

## Purpose
This file manages TC tunnel encapsulation metadata for SFC MAE offload. It binds tunnel keys to neighbour entries, builds VXLAN/Geneve Ethernet/IP/UDP tunnel headers, allocates firmware encapsulation metadata, updates dependent rules when neighbour validity changes, and handles egress netdevice teardown.

## Important APIs/Data Structures
Rhashtables store `struct efx_neigh_binder` keyed by namespace and destination IP, and `struct efx_tc_encap_action` keyed by encapsulation type and tunnel key. Public APIs are `efx_tc_init_encap_actions()`, `efx_tc_destroy_encap_actions()`, `efx_tc_fini_encap_actions()`, `efx_tc_check_ready()`, `efx_tc_flower_create_encap_md()`, `efx_tc_flower_release_encap_md()`, `efx_tc_unregister_egdev()`, and `efx_tc_netevent_event()`.

## Control Flow
Create starts by deriving the encap type from the egress tunnel device, checking firmware support, rejecting tunnel options, storing the tunnel key, and inserting or reusing an encap action. A new encap binds to a route-derived neighbour via IPv4 or IPv6 route lookup, records MAC validity and TTL, links itself to the neighbour users list, resolves destination mport from the egress representor, generates an outer header, and allocates MAE encap metadata. Neighbour update events find the binder, update MAC/valid state, and schedule work. The worker updates firmware metadata and moves rule users between fallback and active action-set firmware IDs depending on readiness.

## Dependencies
The file depends on `tc_encap_actions.h`, `tc.h`, `mae.h`, kernel route/neighbour APIs, VXLAN/Geneve header definitions, netevent notifications, ARP/ND tables, rhashtable, refcounting, RCU, and the TC mutex.

## Integration Points
Hardware integration uses `efx_mae_check_encap_type_supported()`, `efx_mae_allocate_encap_md()`, `efx_mae_update_encap_md()`, `efx_mae_free_encap_md()`, and `efx_mae_update_rule()`. TC flower integration comes through action sets that reference encap metadata. Netdevice notifier integration handles unregistering egress devices, and netevent integration consumes neighbour updates.

## Risks
Neighbour and encap lifetimes are complex: route lookups hold netdevice and namespace references, updates race with unregister, and `dying` plus RCU are used to suppress late events. Unsupported cases include non-VXLAN/Geneve devices, Geneve options, unsupported tunnel modes, and IPv6 encap without IPv6 build support. Header generation must avoid leaking uninitialized bytes, so updates zero the header buffer before regenerating.

## Test/Build Signals
Build signals include IPv6 conditional compilation, VXLAN/Geneve headers, and MAE helpers. Runtime signals include extack messages for unsupported tunnel types/options/modes, route or neighbour lookup failures, off-switch egress devices, and firmware update errors. Functional tests should cover neighbour invalid-to-valid transitions, fallback rule updates, egress unregister, and refcounted encap reuse.
