# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.c

## Purpose
This file implements switchdev offload for Spectrum bridge, VLAN, FDB, MDB, multicast router, VXLAN, and bridge-port attribute handling. It translates Linux bridge/switchdev events into Spectrum FID, SFD, PGT, NVE, STP, learning, flooding, security, and ageing hardware programming.

## Important APIs/Data Structures
`struct mlxsw_sp_bridge` owns global bridge offload state, FDB notification delayed work, ageing time, the single VLAN-aware bridge guard, bridge device list, MID bitmap, and operation tables for 802.1Q, 802.1D, and 802.1ad bridges. `struct mlxsw_sp_bridge_device` represents an offloaded bridge master, with ports, MDB entries, MDB hash table, multicast flags, mrouter flag, VLAN-awareness, and selected bridge ops. `struct mlxsw_sp_bridge_port` tracks a bridge member device, VLAN list, refcount, STP state, bridge flags, mrouter status, and either LAG ID or system port. `struct mlxsw_sp_bridge_vlan` groups port VLANs for a bridge port and VID.

`struct mlxsw_sp_bridge_ops` abstracts per-bridge-mode behavior for port join/leave, VXLAN join, FID get/lookup, and FID-to-VID translation. `struct mlxsw_sp_mdb_entry` and `struct mlxsw_sp_mdb_entry_port` model multicast database entries, PGT MID membership, and mrouter references.

## Control Flow
Initialization allocates `mlxsw_sp->bridge`, installs common 802.1Q/802.1D ops, lets ASIC ops select 802.1ad behavior, sets default FDB ageing, registers switchdev notifiers, and initializes delayed FDB notification work. Bridge port join creates or references a bridge device and bridge port, invokes mode-specific join, replays netdevice enslave state, and rolls back on failure. VLAN object add creates/matches port VLANs, maps them into FIDs, sets flooding, VLAN membership, PVID, learning, STP, and bridge VLAN linkage; deletion reverses this and flushes FDB/MDB where needed.

FDB control has two directions. User/switchdev FDB add/delete events are deferred into work items and program SFD records for local ports, LAGs, or tunnel destinations. Hardware FDB notifications are polled by `mlxsw_sp_fdb_notify_work()`, decoded from SFN records, transformed into bridge/VXLAN switchdev notifications, and mirrored back into hardware dynamic SFD entries as needed. MDB handling creates PGT MIDs, adds/removes ports and mrouter ports, writes multicast SFD records when multicast snooping is enabled, and carefully deletes MDB entries before emptying PGT membership to avoid transient drops.

VXLAN integration maps bridge FIDs to VNIs, offloads VXLAN bridge ports, handles VLAN-to-VNI changes on VLAN-aware bridges, manages tunnel FDB entries for IPv4 and IPv6 destinations, and calls switchdev notifiers for VXLAN offload status.

## Dependencies
The file uses kernel netdevice, bridge, VLAN, switchdev, VXLAN, workqueue, RTNL, rhashtable, and notifier APIs. Internal dependencies include `spectrum_span.h`, `spectrum_switchdev.h`, `spectrum.h`, `core.h`, `reg.h`, FID helpers, NVE helpers, PGT helpers, router replay/RIF hooks, port VLAN/STP/learning/security functions, and register packers for SFD, SFN, SFDAT, and SFDF.

## Integration Points
It exposes bridge join/leave and VXLAN join/leave entry points to netdevice handling code, `mlxsw_sp_bridge_port_find()` and `mlxsw_sp_bridge_port_stp_state()` to SPAN, and `mlxsw_sp_rif_fdb_op()` to router/RIF code. It calls `mlxsw_sp_span_respin()` after bridge/FDB/VLAN events so mirrored destinations follow topology. It registers global switchdev notifier blocks and relies on devlink/netdevice offload APIs to mark bridge and VXLAN ports as offloaded.

## Risks
The file is highly stateful and rollback-heavy. Failures during VLAN/FID join, multicast membership, bridge replay, or VXLAN remapping must unwind hardware and software state in strict reverse order. Only one VLAN-aware bridge is supported, and VLAN filtering/protocol changes on existing bridges are rejected. Async switchdev work holds netdevice references; leaks or missing frees would persist beyond event handling. FDB notification processing must remove unprocessable hardware entries to avoid repeated notifications. The visible source snapshot contains duplicated fragments in a few places, so compiler validation is important.

## Test/Build Signals
Build signals include switchdev and VXLAN-enabled kernel configurations. Runtime tests should cover bridge create/destroy, port and LAG enslave/unenslave, VLAN-aware and VLAN-unaware bridges, 802.1ad on Spectrum-1 and Spectrum-2 paths, FDB add/delete/offload notifications, hardware learning/ageing, locked port behavior, MDB add/delete with mrouter changes, multicast snooping toggles, VXLAN VNI mapping and FDB offload, and clean finalization with no non-empty bridge lists.
