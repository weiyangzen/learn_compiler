# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_dcbnl.c

## Purpose
`en_dcbnl.c` implements mlx5e Data Center Bridging netlink operations. It exposes IEEE and CEE DCB controls for ETS, PFC, DSCP application priority mapping, DCBX mode, max-rate limits, buffer configuration, trust state, and initial DCB state.

## Important APIs/Data Structures
- `mlx5e_dcbnl_ops` is the `struct dcbnl_rtnl_ops` installed on capable netdevices.
- IEEE callbacks include ETS get/set, PFC get/set, max-rate get/set, DSCP app set/delete, DCBX get/set, and buffer get/set.
- CEE callbacks include setall/state/permhwaddr, PG configuration, PFC config/state, capabilities, and number-of-TCs.
- Internal helpers build TC groups and bandwidth arrays, validate ETS, switch DCBX mode, set trust state, update DSCP-to-priority mappings, initialize DSCP app entries, and query buffer cell size.
- `priv->dcbx`, `priv->dcbx_dp`, and `priv->channels.params.tx_min_inline_mode` are the main driver state touched by this file.

## Control Flow
Netdev build installs DCBNL ops when the device has vport-group-manager and QoS capability. Initialization queries trust state and DSCP mappings, queries DCBX operating mode, sets advertised DCBX caps, computes max-rate limits, queries buffer cell size, and initializes ETS defaults.

ETS get reads priority-to-TC, TC group, and bandwidth allocation from firmware and reconstructs IEEE TSA state. ETS set validates priority range and ETS bandwidth sum, builds firmware TC groups and bandwidth values, writes priority mapping, groups, and bandwidth allocation. PFC set updates port PFC, toggles link when needed, updates cable length, and may reconfigure port buffers if software owns them. DSCP app set/delete switches trust state between PCP and DSCP as needed and updates firmware DSCP mapping plus the kernel DCB app table.

Max-rate conversion maps between kernel Kbps values and mlx5 100 Mbps/Gbps units. Buffer operations query or manually configure priority-to-buffer and buffer sizes. Trust changes use `mlx5e_safe_switch_params()` so TX min-inline mode is adjusted when DSCP trust requires IP inline headers.

## Dependencies
The file depends on Linux DCBNL/IEEE/CEE types, mlx5 port query/set APIs, port buffer helpers, QoS/DCBX/QCAM capability macros, netdev locking, channel parameter switching, and mlx5 min-inline queries.

## Integration Points
The kernel DCBNL subsystem calls the installed ops for user requests. Port buffer code is invoked when PFC/cable/buffer configuration changes. Channel switching integrates trust-state changes with TX inline requirements. Firmware port registers hold ETS, PFC, DCBX, DSCP, trust, max-rate, and buffer state.

## Risks
ETS validation must preserve a legal 100 percent bandwidth sum for ETS TCs, including special handling for zero-bandwidth ETS groups. Trust-state changes can require channel reset if TX min-inline mode changes. DSCP app bookkeeping must stay synchronized with firmware mappings and kernel DCB app entries, especially on errors. PFC changes can trigger link toggle and buffer reconfiguration. Max-rate unit conversion has hardware upper limits and rounds small nonzero 100 Mbps rates up to one unit.

## Test/Build Signals
Build signals include DCBNL, mlx5 port buffer, QCAM, and safe channel parameter switch APIs. Runtime signals include `dcbtool`/`lldptool`/iproute DCB commands succeeding on capable devices, ETS/PFC state round-tripping through firmware, DSCP app entries changing trust state and mappings, buffer changes applying only when supported, max-rate limits rejecting out-of-range values, and initialization producing sane default ETS and DCBX capability state.
