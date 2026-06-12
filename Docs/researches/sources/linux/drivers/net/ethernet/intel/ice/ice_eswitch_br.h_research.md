# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_eswitch_br.h

## Purpose
`ice_eswitch_br.h` defines the private data model and public entry points for ICE eswitch bridge offloads. It describes FDB keys and entries, hardware flow ownership, bridge ports, bridge instances, offload notifier state, queued FDB work, VLAN metadata, helper container macros, and the VLAN-ID validity rule used by the implementation.

## Important APIs and Data Structures
- `struct ice_esw_br_fdb_data` is the rhashtable key containing MAC address and VLAN ID.
- `struct ice_esw_br_flow` owns the hardware forward and guard rule handles for an offloaded FDB entry.
- `struct ice_esw_br_fdb_entry` stores key data, hash/list nodes, user-added flag, associated netdev, bridge port, hardware flow, and last-use timestamp.
- `enum ice_esw_br_port_type` distinguishes uplink and VF representor bridge ports.
- `struct ice_esw_br_port` binds a bridge to a VSI, port type, VSI index, optional PVID, representor ID, and per-port VLAN xarray.
- `struct ice_esw_br` stores one bridge's offload parent, port xarray, FDB hash/list, bridge ifindex, flags, and ageing time.
- `struct ice_esw_br_offloads` stores PF-level bridge offload state, notifier blocks, workqueue, and delayed ageing work.
- Public functions are `ice_eswitch_br_offloads_init()`, `ice_eswitch_br_offloads_deinit()`, and `ice_eswitch_br_fdb_flush()`.

## Control Flow
- The header has minimal executable logic: `ice_eswitch_br_is_vid_valid()` returns true only for VLAN IDs greater than 1.
- Implementation code uses the container macros to recover bridge offload or FDB work structures from notifier/work callbacks.
- The declared lifecycle functions are called by eswitch mode transitions, while FDB flush is used during bridge/VLAN teardown paths.

## Dependencies
- Includes `linux/rhashtable.h` and `linux/workqueue.h`.
- Uses networking constants and types such as `ETH_ALEN`, `struct net_device`, switchdev FDB info, bridge VLAN flags, and VLAN IDs.
- Uses ICE-local types such as `struct ice_pf`, `struct ice_vsi`, and `struct ice_rule_query_data`.
- The implementation relies on xarray, list, notifier, and delayed work fields declared here.

## Integration Points
- Included by `ice_eswitch.c` to initialize and deinitialize bridge offloads with switchdev mode.
- Included by `ice_eswitch_br.c` as its primary private contract.
- `repr->br_port` and `pf->br_port` store pointers to `struct ice_esw_br_port` objects declared here.
- The VLAN validity helper directly shapes hardware rule lookup construction and FDB offload behavior.

## Risks
- The FDB key excludes the bridge ifindex, so the implementation's one-bridge-per-eswitch restriction is essential.
- `ice_eswitch_br_is_vid_valid()` treats VLAN 0 and 1 as non-offloaded lookup VLANs; callers must preserve this behavior for untagged/trunk handling.
- `struct ice_esw_br_fdb_work` owns a copied MAC address and a held netdev reference in the implementation; lifecycle mistakes can leak memory or references.
- Port VLAN state is xarray-backed and tied to PVID programming; cleanup must erase VLAN entries and clear port VLAN configuration together.

## Test and Build Signals
- Compile checks should verify this header remains consistent with `ice_eswitch_br.c` field access and function definitions.
- Switchdev builds should expose the lifecycle functions to `ice_eswitch.c`; non-switchdev builds do not use this bridge header directly through stubs.
- Runtime signals include correct FDB hash lookup by MAC/VLAN, correct ageing behavior using `last_use`, and correct bridge port cleanup through pointers stored on PFs and representors.
