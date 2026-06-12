# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.c

## Purpose
This file implements common Network Virtualization Edge management for Spectrum. It owns global NVE tunnel configuration, VXLAN ops dispatch, NVE multicast flood lists, IPv6 address mappings for learned entries, FID enable/disable flow, port NVE init, QoS/ECN tunnel tables, and resource discovery.

## Important APIs/Data Structures
- Public APIs include `mlxsw_sp_nve_init()`, `mlxsw_sp_nve_fini()`, `mlxsw_sp_nve_fid_enable()`, `mlxsw_sp_nve_fid_disable()`, flood IP add/delete, IPv6 address KVDL/map helpers, learned IP resolve, and port init/fini.
- `struct mlxsw_sp_nve` stores current shared tunnel config, multicast-list hash, IPv6 mapping hash/list, ops array, active tunnel count, per-protocol multicast record capacity, tunnel KVDL index, and underlay RIF index.
- Multicast flooding uses `mlxsw_sp_nve_mc_list` per FID, `mlxsw_sp_nve_mc_record` per TNUMT KVDL entry, and `mlxsw_sp_nve_mc_entry` per underlay destination IP.
- `struct mlxsw_sp_nve_ops` abstracts NVE type-specific behavior; the arrays currently point to VXLAN ops for Spectrum-1 and Spectrum-2.

## Control Flow
Initialization allocates NVE state, initializes the multicast and IPv6 rhashtables, configures NVE QoS, initializes ECN encap/decap tables, and queries multicast record capacities. FID enable validates type-specific offloadability, derives a normalized config, rejects conflicts with an already active tunnel, initializes the shared tunnel on first use, sets VNI on the FID, and replays the NVE FDB. Disable flushes flood IPs, hardware FDB entries, and IPv6 mappings for the FID, clears offload marks, clears the FID VNI, and decrements/finalizes the shared tunnel.

Flood IP add gets or creates a per-FID multicast list, adds an IPv4 or IPv6 underlay destination to a record, refreshes TNUMT hardware records, and sets the FID flood index to the first record. Deletion clears the FID flood index only when the last record/entry is about to go away and handles record chain maintenance.

IPv6 learned FDB entries maintain a MAC+FID to IPv6 address hash so address references can be released when entries are replaced, deleted, or the FID is disabled.

## Dependencies
The file depends on mlxsw registers TNUMT, SFDF, TNQDR, TNQCR, TNEEM, TNDEM, KVDL allocation, FID NVE/VNI helpers, IPv6 address KVDL helpers, VXLAN ops, Linux rhashtable/list APIs, rtnl assertions, and ECN helpers.

## Integration Points
- VXLAN-specific behavior is supplied by `spectrum_nve_vxlan.c`.
- FID code calls NVE FID enable/disable and flood-index helpers.
- Switchdev/VXLAN FDB replay and offload clearing are delegated through NVE ops.
- KVDL is shared with other tunnel and multicast features for TNUMT records and tunnel adjacency.
- Port initialization writes TNQDR for local ports that participate in NVE.

## Risks
- Only one active NVE tunnel configuration is allowed; conflicting VXLAN devices are rejected after comparing full normalized config.
- Multicast record deletion is subtle because the first record KVDL index is stored in the FID. Deleting the first record in a multi-record list swaps KVDL indices with the next record instead of changing the FID pointer.
- IPv6 entries require balanced KVDL address references on add, replace, delete, and FID flush.
- `num_nve_tunnels` is documented as RTNL-protected; callers must hold the expected locking.
- Hardware flush and offload-clear operations during FID disable are best-effort in some paths and may hide register write failures.

## Test/Build Signals
- Tests should cover NVE init/fini, resource-query failure, ECN table programming, multiple FIDs sharing identical config, conflicting config rejection, flood IP add/delete/flush for IPv4 and IPv6, multi-record TNUMT chains, learned IPv6 replace/delete, and FID disable cleanup.
