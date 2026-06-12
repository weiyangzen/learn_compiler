# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve_vxlan.c

## Purpose
This file implements VXLAN-specific NVE operations for Spectrum-1 and Spectrum-2. It validates Linux VXLAN device configuration, converts it to common NVE config, programs VXLAN tunnel registers, manages parsing depth and UDP destination parsing, promotes/demotes router decap, and replays/clears VXLAN FDB offload state.

## Important APIs/Data Structures
- Exports `mlxsw_sp1_nve_vxlan_ops` and `mlxsw_sp2_nve_vxlan_ops`.
- Uses Linux `struct vxlan_dev` and `struct vxlan_config` from netdevice private data.
- Common config is filled into `struct mlxsw_sp_nve_config`.
- Spectrum-1 uses underlay VR id in TNGCR and RTDP without egress RIF.
- Spectrum-2 gets an underlay RIF, enables tunnel-port learning through TNPC, sets SPVTR tunnel-port VLAN behavior, sets decap ethertype through SPVID, and programs RTDP with egress router interface.

## Control Flow
Offload validation rejects multicast remote IP, missing source address, bound local interface, non-default source port range, non-inherited TOS, inherited or zero TTL, nonzero flow label, and unsupported VXLAN flags. IPv4 requires zero UDP checksum TX; IPv6 requires zero checksum TX and RX. Spectrum-1 additionally rejects 802.1ad bridge ethertype.

Config generation records VXLAN type, TTL, learning flag, main underlay table, source protocol/address, UDP destination port, and flow label. Init first sets the VXLAN UDP parser port and increments parsing depth, then programs generation-specific VXLAN config and RTDP, then promotes router decap for the underlay source. Failure paths unwind in reverse. Fini demotes decap, clears generation-specific config, decrements parsing depth, and clears the parser UDP port.

FDB callbacks call Linux VXLAN replay and clear-offload helpers after validating the netdevice is VXLAN.

## Dependencies
The file depends on Linux VXLAN APIs, random byte generation for UDP source-port prefix selection, mlxsw registers TNGCR/RTDP/TNPC/SPVID/SPVTR, parsing depth and VXLAN UDP parser helpers, and router NVE promote/demote or underlay-RIF helpers.

## Integration Points
- Common NVE code invokes this file through `struct mlxsw_sp_nve_ops`.
- VXLAN FDB replay feeds switchdev notifier handling through `mlxsw_sp_switchdev_notifier`.
- Router decap promotion connects tunnel destination matching to the NVE tunnel index allocated by common NVE code.
- Spectrum-2 underlay RIF references are acquired and released by config set/clear.

## Risks
- Validation mirrors hardware limits, not all Linux VXLAN flexibility. Local interface binding, multicast remote IP, custom source port ranges, and TTL inheritance are intentionally rejected.
- Spectrum-2 config has multiple hardware side effects; rollback must undo learning, TNGCR, SPVTR, and underlay RIF references correctly.
- Random UDP source-port prefix is generated at config time and constrained to the Linux default range upper byte.
- Common NVE conflict detection depends on this file filling stable normalized config values.

## Test/Build Signals
- Tests should cover VXLAN flag acceptance/rejection for IPv4 and IPv6, TTL/TOS/source/remote validation, Spectrum-1 802.1ad rejection, init rollback at each register step, FDB replay, offload clearing, and decap promote/demote lifecycle.
