# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_dcb.c

## Purpose
This file implements Data Center Bridging netlink operations for Spectrum ports. It exposes IEEE ETS, PFC, APP priority mapping, max-rate, DCBX mode, and buffer controls through `struct dcbnl_rtnl_ops`, while translating those requests into Spectrum register writes and shared-buffer headroom changes.

## Important APIs and Data Structures
The main public APIs are `mlxsw_sp_port_dcb_init()` and `mlxsw_sp_port_dcb_fini()`, which allocate per-port DCB state and attach `mlxsw_sp_dcbnl_ops` to `net_device->dcbnl_ops`. Per-port state lives under `mlxsw_sp_port->dcb` and includes `struct ieee_ets`, `struct ieee_maxrate`, `struct ieee_pfc`, and a trust-state enum.

Important callbacks include `mlxsw_sp_dcbnl_ieee_getets/setets()`, `mlxsw_sp_dcbnl_ieee_setapp/delapp()`, `mlxsw_sp_dcbnl_ieee_getmaxrate/setmaxrate()`, `mlxsw_sp_dcbnl_ieee_getpfc/setpfc()`, `mlxsw_sp_dcbnl_getbuffer/setbuffer()`, and the fixed DCBX mode callbacks. Register update helpers program QPTS, QRWE, QPDP, QPDPM, QPDSM, QEEC, PPCNT, and PFCC.

## Control Flow
ETS set validates that traffic-selection algorithms are strict or ETS and that ETS bandwidth totals 100 when ETS classes exist. It then programs egress scheduler elements, priority-to-TC mapping, and ingress headroom. Rollback restores the previous priority map and scheduler weights on failure.

APP changes first update the kernel DCB APP table. Then `mlxsw_sp_port_dcb_app_update()` derives the default priority, DSCP-to-priority map, and priority-to-DSCP rewrite map, writes QPDP/QPDPM/QPDSM, and switches trust state to PCP or DSCP. If hardware update fails after adding an APP entry, the APP entry is deleted.

PFC set rejects enabling PFC while global PAUSE is enabled, recalculates lossless headroom using the requested PFC delay, configures port buffers, writes PFCC, and stores the new PFC state. On PFCC failure it restores original headroom. Buffer get/set reports or applies the headroom buffer sizes and priority-to-buffer mapping; setbuffer is allowed only in TC headroom mode.

## Dependencies
The file depends on `spectrum.h` for port state and shared headroom helpers, and `reg.h` for register pack/write/query helpers. It relies on Linux DCBNL structures and helper functions such as `dcb_ieee_setapp()`, `dcb_ieee_delapp()`, and DSCP/priority map extraction helpers.

## Integration Points
`spectrum_buffers.c` supplies the headroom reset and configure functions used by ETS, PFC, and buffer callbacks. EtHTool pause handling must coordinate with PFC because this file rejects PFC when PAUSE is enabled and the ethtool path rejects PAUSE when PFC is enabled. Scheduler functions such as `mlxsw_sp_port_ets_set()`, `mlxsw_sp_port_prio_tc_set()`, and `mlxsw_sp_port_ets_maxrate_set()` are provided by the broader Spectrum port code.

## Risks
DCB updates span multiple hardware registers and local cached state, so rollback correctness is important. APP updates can leave software and hardware temporarily divergent if later hardware writes fail, especially for delete operations that only log update failure. PFC and PAUSE are mutually exclusive; code paths outside this file must preserve that invariant. Buffer set only works in TC mode, so callers need a clear headroom-mode transition path.

## Test and Build Signals
Build signals include successful registration of `dcbnl_rtnl_ops` and no missing DCB or register symbols. Runtime signals include `dcbtool`/`lldptool` or netlink DCB commands reading and setting ETS/PFC/APP state, visible PPCNT PFC counters, expected failures for unsupported APP selectors and PAUSE/PFC conflicts, and no headroom configure failures under valid MTU and speed combinations.
