# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_eswitch_br.c

## Purpose
`ice_eswitch_br.c` implements switchdev bridge offloads for the ICE eswitch. It tracks one bridge per eswitch, creates bridge port objects for uplink and port representors, offloads FDB entries as hardware switch rules, handles VLAN filtering/PVID metadata, listens to netdev and switchdev notifiers, and ages dynamic FDB entries.

## Important APIs and Data Structures
- Public lifecycle APIs are `ice_eswitch_br_offloads_init()` and `ice_eswitch_br_offloads_deinit()`.
- Public FDB cleanup API is `ice_eswitch_br_fdb_flush()`.
- The core containers are declared in `ice_eswitch_br.h`: `struct ice_esw_br_offloads`, `struct ice_esw_br`, `struct ice_esw_br_port`, `struct ice_esw_br_fdb_entry`, `struct ice_esw_br_flow`, and `struct ice_esw_br_vlan`.
- `ice_fdb_ht_params` defines rhashtable lookup by MAC/VLAN key (`struct ice_esw_br_fdb_data`).
- Hardware rule helpers create/delete forward and guard rules using `ice_add_adv_rule()` and `ice_rem_adv_rule_by_id()`.
- Notifier handlers include `ice_eswitch_br_switchdev_event()`, `ice_eswitch_br_event_blocking()`, and `ice_eswitch_br_port_event()`.

## Control Flow
- Initialization allocates `ice_esw_br_offloads`, creates an ordered workqueue, registers non-blocking switchdev, blocking switchdev, and netdevice notifiers, then starts delayed ageing work.
- Bridge ports are created from `NETDEV_CHANGEUPPER` events when a valid ICE PF netdev, representor, or LAG master is linked to a Linux bridge. The code supports a single bridge ifindex per eswitch.
- FDB add/delete switchdev events are copied into work items, queued on the bridge workqueue, and processed under RTNL. Add creates a flow, inserts an rhashtable/list entry, and notifies switchdev that the entry is offloaded. Delete finds and removes the matching entry.
- Flow creation installs a forwarding rule and a guard rule. Uplink ports use egress rule setup; VF representor ports use ingress rule setup. VLAN lookup elements are added only for valid offloaded VLAN IDs.
- VLAN object add/delete events maintain per-port VLAN xarrays. PVID plus untagged flags trigger VF port VLAN programming; unsupported partial push/pop combinations return `-EOPNOTSUPP`.
- Bridge attributes update VLAN filtering state or ageing time. Changing VLAN filtering flushes existing FDB entries.
- Delayed update work scans dynamic FDB entries and removes entries older than bridge ageing time, then reschedules itself.
- Deinit cancels work, unregisters notifiers, destroys the workqueue, takes RTNL to wait for in-flight notifier work, flushes ports/FDB/rhashtable state, and frees offload state.

## Dependencies
- Includes ICE core, bridge header, representor, switch, VLAN, VF VLAN ops, and trace headers.
- Depends on Linux switchdev, bridge, netdevice upper/lower, RTNL, workqueue, xarray, rhashtable, VLAN, and jiffies/time helpers.
- Depends on ICE switch rule APIs and advanced lookup/action structures to program hardware offloads.
- Depends on representor helpers to identify port representor netdevs and obtain `struct ice_repr`.
- Depends on LAG master traversal to find the ICE uplink when a bridge upper event references a bonded device.

## Integration Points
- Called from `ice_eswitch.c` when switchdev mode resources are enabled or disabled.
- Receives Linux bridge topology and FDB events through registered netdevice and switchdev notifiers.
- Stores uplink bridge port state on `pf->br_port` and representor bridge port state on `repr->br_port`.
- Uses `call_switchdev_notifiers()` to report hardware offload add/delete status back to the bridge.
- Programs underlying hardware forwarding through ICE advanced switch rule APIs.

## Risks
- Only one bridge per eswitch is supported; attempts to link ports to another bridge return `-EOPNOTSUPP`.
- FDB entries are stored in both rhashtable and list; every create/delete/unwind path must keep both structures synchronized.
- VLAN handling intentionally does not support untagged filtering in non-VLAN-filtering mode and requires PVID and untagged flags together for port VLAN push/pop.
- PVID programming is unsupported on the uplink and only one PVID is allowed per port.
- Work item allocation uses `GFP_ATOMIC` in notifier context and then takes RTNL in worker context; missed `dev_put()` or deallocation would leak references.
- Deinit ordering is sensitive because notifier callbacks may already be in progress even after unregistering.

## Test and Build Signals
- Build coverage requires switchdev bridge-related kernel APIs plus ICE representor and switch rule APIs.
- Runtime setup signals include successful allocation of `ice_bridge_wq` and successful registration of all three notifier blocks.
- Bridge tests should cover adding/removing uplink and representor ports, adding/deleting static and learned FDB entries, changing ageing time, toggling VLAN filtering, and adding/deleting VLAN/PVID objects.
- Hardware offload tests should confirm that forward and guard rules are created and removed on FDB changes, and that switchdev notifications mark entries as offloaded.
- Teardown tests should verify that disabling switchdev mode cancels delayed work, unregisters notifiers, flushes FDB/ports/VLANs, and leaves no stale `pf->br_port` or `repr->br_port` pointers.
