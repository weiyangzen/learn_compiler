# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/eswitch_offloads.c

## Purpose

`eswitch_offloads.c` implements mlx5 eswitch switchdev/offload mode. It creates the offload steering tables, programs offloaded FDB rules, handles split/forward rules, manages representor load state, allocates vport metadata, coordinates peer eswitches through devcom, and exposes devlink controls for eswitch mode, inline mode, encap mode, port metadata, and port function attributes.

The file is the operational counterpart to the core lifecycle in `eswitch.c`: when the eswitch enters offloads mode, this file builds the flow-steering topology and representor environment needed for TC and switchdev forwarding.

## Important APIs/Data Structures

- `mlx5_eswitch_add_offloaded_rule()` installs TC/offloaded FDB rules using `struct mlx5_flow_attr` and `struct mlx5_esw_flow_attr`.
- `mlx5_eswitch_add_fwd_rule()` installs split forwarding rules that forward early destinations and then jump to a per-vport FDB table.
- `mlx5_eswitch_del_offloaded_rule()` and `mlx5_eswitch_del_fwd_rule()` remove rules, decrement flow counters, release chain/per-vport tables, and clean up indirect or term-table resources.
- `esw_offloads_enable()` and `esw_offloads_disable()` create and destroy the offloads runtime, including metadata, mapping pool, steering, representors, RoCE state, adjacent VHCAs, and FDB active/inactive handling.
- `esw_offloads_steering_init()` creates the indirect-table manager, offloads ACLs, offloads namespace table, restore table, slow FDB, TC miss table, chains, vport RX groups, and drop rule.
- `mlx5_esw_offloads_rep_add/remove/load/unload()` and representor registration APIs manage `esw->offloads.vport_reps` and per-representor state transitions.
- Metadata helpers allocate 16-bit source-port metadata split into PF number and vport id and expose metadata for match or set operations.
- Devlink APIs include mode set/get, inline mode set/get, encap mode set/get, port metadata param, port hardware address, RoCE, migratable, PF state, IPsec controls, and max IO EQ settings.

## Control Flow

Offloads enable begins in `esw_offloads_enable()`. It initializes term-table locking, sets up adjacent VHCAs, enables RoCE, initializes host-controller numbering, allocates per-vport metadata if supported, enables passing metadata registers from FDB to vport, creates the reg-c0 mapping pool, and calls `esw_offloads_steering_init()`. It then activates or deactivates FDB/MPFS based on `offloads_inactive`, forces VF link state to down so representors own link state, loads the uplink representor first, and enables PF/VF/ECPF/ECVF/adjacent vports.

Rule add flow in `mlx5_eswitch_add_offloaded_rule()` validates offloads mode, VLAN action support, and IPsec forwarding constraints. It constructs `mlx5_flow_act`, VLAN push data, flow source, destination array, optional counters, match-level flags, modify-header actions, ASO/meter state, and then chooses the target table. Split rules use `mlx5_esw_vporttbl_get()`; chain/prio rules use `mlx5_chains_get_table()`; plain rules use the supplied flow table. Source-port matching uses metadata when enabled, otherwise firmware source port/VHCA fields. Rules may be installed directly or through a termination table.

Destination setup handles slow path, sample, accept, MTU post-meter, indirect tables, chain source-port rewrite, direct vport forwarding, destination flow tables, destination chains, extra split tables, tunnel reformat, and IPsec TX policy forwarding. Cleanup mirrors allocation by releasing chains, per-vport tables, indirect tables, decap-indirect state, and term-table handles.

Devlink mode changes enter `mlx5_devlink_eswitch_mode_set()`. The function validates firmware reset, Socket Direct constraints, active/inactive switchdev toggles, busy state, blockers, traps, and netns immutability. It disables the current eswitch, switches mode, starts offloads or legacy mode, and restores state on failure where possible.

## Dependencies

The implementation depends on `eswitch.h`, offload ACL helpers, indirect table helpers, mlx5 flow steering, FS chains, devcom, EQ, RDMA/RoCE controls, representor APIs, TC offload helpers, mapping contexts, LAG, post-meter support, firmware reset state, and devlink. It uses firmware capabilities for metadata registers, merged eswitch, tunnel reformat/decap, ignore-flow-level, chain/prio support, inline mode, VHCA management, and per-function HCA capability changes.

Core kernel dependencies include xarrays, IDA allocation, atomics, mutexes, hashtables, netlink extack reporting, workqueues, and rtnl/netns handling.

## Integration Points

This file integrates the eswitch with TC flower/offload rule programming, representor netdevices and IB reps, devlink eswitch controls, LAG/shared FDB peer devices, IPsec offload policy, SF/VF port function management, and firmware flow-steering namespaces. It calls back into core eswitch lifecycle for vport enable/disable and host PF HCA activation, while `eswitch.c` calls this file for switchdev enable, disable, representor setup, and devlink mode operations.

Peer integration is handled through devcom: paired eswitches set each other as flow namespace peers, add peer miss rules, notify loaded representors of pair/unpair events, and track peer counts/readiness in xarrays.

## Risks

- Resource rollback is complex because enable and rule-add paths allocate many firmware objects in sequence; cleanup order must stay exactly opposite of setup.
- Source-port identification changes between metadata and raw source-port matching depending on firmware support and devlink metadata settings.
- Rule destination logic combines chains, indirect tables, source-port rewrite, tunnel reformat, IPsec policy forwarding, counters, sampling, and post-meter handling; invalid combinations must be rejected early.
- Mode, inline, and encap changes are blocked by active flows, IPsec users, or eswitch users, but concurrency relies on `mode_lock`, `user_count`, and `eswitch_operation_in_progress`.
- Shared FDB/devcom pairing must stay symmetric across peers; partial pairing failures require unpairing both directions and clearing namespace peers.
- Active/inactive switchdev mode creates a drop-root table and toggles MPFS/adjacent vports, so failure or stale state can disconnect traffic.

## Test/Build Signals

Build coverage should include eswitch offloads, TC cls act, devlink, representors, LAG/devcom, SF, and optional XFRM offload. Runtime validation should exercise devlink mode transitions between legacy, switchdev, and inactive switchdev; encap mode changes with no active flows; inline mode setting before flows exist; TC offloaded rules with direct vport destinations, split destinations, chains, counters, modify-header, tunnel reformat, sample, accept, MTU, and slow path; peer eswitch pairing/unpairing; representor load/unload; metadata allocation exhaustion; and IPsec VF offload toggles. Failure injection should cover each steering-table creation step, per-vport table get/put balance, mapping pool creation, metadata setup, and representor load errors.
