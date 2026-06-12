# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum.h

## Purpose

`spectrum.h` is the shared interface for the Spectrum driver family. It defines the central driver state, per-port state, resource IDs/names, operation tables for ASIC-generation differences, and cross-module function declarations used by switching, routing, ACL, KVDL, NVE, buffers, counters, qdiscs, traps, policers, PTP, SPAN, and port-range code.

## Important APIs/Data Structures

- `struct mlxsw_sp` is the main driver object. It holds core/bus pointers, ports, base MAC, LAG and port mappings, subsystem handles, notifier blocks, hash tables, parsing state, generation-specific ops, listener arrays, and PGT/LAG metadata.
- `struct mlxsw_sp_port` models a netdevice-backed local port, including per-CPU stats, local port ID, LAG/split/security flags, PVID, link pause/autoneg state, DCB settings, immutable mapping, delayed stats work, VLAN list/default VLAN, qdisc/ACL flow blocks, PTP state, max speed, headroom, and thermal baseline.
- `enum mlxsw_sp_resource_id` and `MLXSW_SP_RESOURCE_NAME_*` define devlink resource IDs/names for KVD, KVDL partitions, SPAN, counters, policers, RIFs, and port-range registers.
- Operation tables include `mlxsw_sp_kvdl_ops`, `mlxsw_sp_acl_tcam_ops`, `mlxsw_sp_mr_tcam_ops`, `mlxsw_sp_ptp_ops`, `mlxsw_sp_port_type_speed_ops`, `mlxsw_sp_fid_core_ops`, and mall/policer/trap-related ops.
- Inline helpers cover port bitmaps, tunnel ECN decapsulation, VxLAN bridge discovery, VxLAN mapped VID lookup, pause state, LAG member lookup, VLAN lookup, KVDL entry sizing, and flow-block state.

## Control Flow

This header does not own runtime control flow, but it defines the contracts used by it. `spectrum.c` fills `struct mlxsw_sp` with the appropriate ops for the ASIC generation and calls subsystem init functions declared here. Subsystems call back through the ops tables for KVDL allocation, ACL TCAM region/chunk/entry management, multicast route TCAM programming, PTP timestamping, FID core initialization, and hardware speed encoding. Inline helpers provide small decision points used throughout the driver, such as whether a lower netdevice is a Spectrum port or which VLAN entry matches a VID.

## Dependencies

The header includes Linux networking and kernel headers for netdevice, ethtool, rhashtable, bridge/VLAN, DCB, notifier, namespace, spinlock, psample, TC classifier, RED, VxLAN, flow offload, and ECN. Internal includes are `port.h`, `core.h`, `core_acl_flex_keys.h`, `core_acl_flex_actions.h`, and `reg.h`.

## Integration Points

Every listed implementation file integrates through this header. `spectrum.c` implements many declared APIs. `spectrum1_kvdl.c` and `spectrum2_kvdl.c` publish `mlxsw_sp*_kvdl_ops`. `spectrum1_acl_tcam.c` and `spectrum2_acl_tcam.c` publish TCAM ops. `spectrum1_mr_tcam.c` publishes MR TCAM ops. Other Spectrum modules, while outside this work item, are represented by declarations for buffers, switchdev, router, ACL, NVE, traps, ethtool, policers, PGT, and port ranges.

## Risks

- `struct mlxsw_sp` is a broad integration object; adding fields or changing init assumptions can create ordering dependencies across many subsystems.
- Ops table contracts must remain generation-neutral. A missing callback or wrong `priv_size` / `region_priv_size` / `entry_priv_size` causes subtle allocation or callback failures in generic code.
- Inline helpers assume specific locking contexts in callers, for example lower-device walks and rhashtable lookups may require RTNL or RCU externally.
- Resource and KVDL entry type enums are shared by multiple generations; adding an entry type requires corresponding generation-specific allocator support.
- Many declarations expose hardware-facing APIs without local validation in the header, so correctness is enforced in implementation modules.

## Test/Build Signals

The strongest build signal is that all Spectrum modules compile with consistent struct and ops declarations. Runtime signals include successful generation-specific ops selection, subsystem initialization through these contracts, netdevice feature operations, TC offload setup, devlink resource reporting, and route/ACL/KVDL users receiving valid callbacks and sizes.
