# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_stats.c

## Purpose

`en_stats.c` implements the mlx5e statistics framework and most NIC statistics groups exported through ethtool and selected netdev/ethtool structured stats APIs. It defines group-level operations for counting, naming, filling, and updating counters from software datapath state, queue counters, vport/vnic command outputs, physical port registers, PCIe counters, per-priority counters, PTP, QoS, channels, TLS, FEC, RMON, pause, and link extended stats.

The central design is a profile-selected ordered array of `struct mlx5e_stats_grp` objects. Generic helpers iterate that array while individual group implementations know how to fetch or aggregate their data.

## Important APIs and Data Structures

- `mlx5e_stats_total_num()` sums `get_num_stats()` across active groups.
- `mlx5e_stats_update()` calls each group's `update_stats()` in reverse group order.
- `mlx5e_stats_update_ndo_stats()` updates only groups marked with `MLX5E_NDO_UPDATE_STATS`.
- `mlx5e_stats_fill()` and `mlx5e_stats_fill_strings()` serialize values and names in forward group order.
- `mlx5e_ethtool_put_stat()` appends one u64 value to the ethtool data cursor.
- `mlx5e_nic_stats_grps[]` is the concrete NIC group list. Its comment notes that group order is opposite update order.
- Software stats group `sw` aggregates per-channel RQ/SQ/XDP/XSK/PTP/QoS counters into `priv->stats.sw`.
- Register/command backed groups include `qcnt`, `vnic_env`, `vport`, `802_3`, `2863`, `2819`, `phy`, `eth_ext`, `pcie`, `per_prio`, and `per_port_buff_congest`.
- Direct ethtool structured getters include `mlx5e_stats_pause_get()`, `mlx5e_stats_fec_get()`, `mlx5e_stats_eth_phy_get()`, `mlx5e_stats_eth_mac_get()`, `mlx5e_stats_eth_ctrl_get()`, `mlx5e_stats_rmon_get()`, `mlx5e_stats_ts_get()`, and `mlx5e_get_link_ext_stats()`.
- Descriptor arrays of `struct counter_desc` bind user-visible counter names to offsets in software structs or firmware command/register output buffers.

## Control Flow

Stats consumers first ask for the total number and strings, then trigger updates and value filling. The profile supplies `stats_grps` and `stats_grps_num`; if the profile lacks a count callback, the generic helpers report zero groups.

For generic group updates, `mlx5e_stats_update()` iterates from the last group to the first. This matters because `mlx5e_nic_stats_grps[]` presents fill order but update order is deliberately reversed. Value filling then iterates forward so names and data align.

The software group update clears `priv->stats.sw`, refreshes active page-pool stats, then aggregates every saved channel's RQ, SQ, channel, XDP redirect, RX-XDP-TX, AF_XDP RQ, and AF_XDP SQ counters. It also folds in PTP and QoS SQ/RQ stats where opened.

Hardware-backed groups generally follow a pattern: compute the number of counters based on capabilities, write names from descriptor arrays, fill values from `priv->stats.*` buffers, and update those buffers through `mlx5_cmd_exec_inout()` or `mlx5_core_access_reg()`. Examples include q-counter command aggregation across scalable devices, query-vnic-env, query-vport-counter, PPCNT groups for IEEE/RFC/PHY/per-priority counters, and MPCNT for PCIe performance.

Structured ethtool helpers bypass the generic group array. They read relevant PPCNT/PMLP/PPHCR data directly, translate fields into kernel ethtool structs, and return early on unsupported capabilities or failed register access.

## Dependencies

The file depends on `en_stats.h` for descriptor macros and stats structs, mlx5 command/register layout macros (`MLX5_SET`, `MLX5_GET`, `MLX5_GET64`, `MLX5_BYTE_OFF`, `MLX5_ST_SZ_*`), ethtool string/stat APIs, page-pool stats, mlx5 port/FEC helpers, KTLS stats hooks, PTP channel structures, QoS HTB state, scalable-device iteration, and capability macros (`MLX5_CAP_*`).

Conditional dependencies include TLS, IPsec, MACsec, and PCIe congestion groups through optional group entries and externally declared groups.

## Integration Points

- The mlx5e profile uses `mlx5e_nic_stats_grps` and `mlx5e_nic_stats_grps_num()` as the default NIC stats inventory.
- Ettool `get_sset_count`, `get_strings`, and `get_ethtool_stats` style paths consume `mlx5e_stats_total_num()`, `mlx5e_stats_fill_strings()`, and `mlx5e_stats_fill()`.
- Netdev stats update paths can use `mlx5e_stats_update_ndo_stats()` for a limited hardware refresh.
- `en_rx.c` and TX datapath files increment per-RQ/per-SQ/channel/XDP/XSK stats that the `sw` and `channels` groups aggregate or expose per queue.
- Port and physical-layer ethtool APIs call the structured stats getters for pause, FEC, MAC/PHY/control, RMON, timestamp, and link extended data.
- Capability checks govern whether optional counters appear, so the exported string/value ABI varies by hardware and configuration.

## Risks

- Name and value order must stay identical. Any mismatch between `get_num_stats()`, `fill_strings()`, and `fill_stats()` corrupts ethtool output alignment.
- Counter offsets assume descriptor arrays match target structures or firmware output layouts exactly. A field layout change without descriptor updates causes wrong values.
- Several groups are capability-dependent and dynamic. Count/string/value logic must use the same conditions, including PFC/global pause and XSK ever-used state.
- Update failures are often ignored, leaving previous values in buffers. This is typical for stats paths but can hide transient command/register failures.
- Software aggregation reads per-channel counters without broad locking. The code relies on counter monotonicity, READ_ONCE/acquire patterns for QoS, and tolerates approximate snapshots.
- The reverse update order means new groups with dependencies must be placed carefully in `mlx5e_nic_stats_grps[]`.
- FEC histogram handling depends on active FEC mode matching hardware histogram type and bounds checks on bin count.

## Test and Build Signals

- Build coverage should include combinations of TLS, IPsec, MACsec, PTP, XDP/XSK, and hardware capability stubs or configs that include/exclude optional groups.
- Ettool tests should verify that reported stat count equals emitted names and values, including dynamic cases for PFC, global pause, XSK ever-used, PTP opened/closed, QoS SQ count, and capability-gated hardware counters.
- Runtime signals include sane aggregation from RX/TX datapath counters into `priv->stats.sw`, stable per-channel stats, and hardware counters changing after traffic.
- Register-command paths should be checked on hardware with and without PPCNT, VNIC env, local loopback counters, PHY statistical/recovery counters, PCIe performance counters, FEC histogram support, and per-traffic-class congestion counters.
- Structured ethtool validation should cover pause stats, MAC/PHY/control stats, RMON histogram ranges, timestamp stats for PTP and DMA timestamp modes, FEC stats/histograms, and link-down event reporting.
