# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/mlx4_stats.h

## Purpose

`mlx4_stats.h` defines the Ethernet statistics data model used by `mlx4_en`. It groups software packet counters, PF hardware counters, per-port software counters, XDP counters, PHY counters, priority flow-control counters, and the aggregate stat-count macros used for ethtool/stat bitmap indexing.

The file is a compact contract between the stats collection code, `struct mlx4_en_priv` in `mlx4_en.h`, and userspace-facing stat presentation.

## Important APIs and Data Structures

- `struct mlx4_en_pkt_stats`: packet-class counters for multicast/broadcast, length/jabber errors, and per-priority Rx/Tx arrays.
- `struct mlx4_en_counter_stats`: PF-style Rx/Tx packet and byte counters.
- `struct mlx4_en_port_stats`: software port counters for TSO, `xmit_more`, queue stop/wake, timeouts, Rx allocation, checksum, and Tx checksum offload.
- `struct mlx4_en_xdp_stats`: XDP drop, redirect, redirect failure, Tx, and Tx-full counters.
- `struct mlx4_en_phy_stats`: physical Rx/Tx packet and byte counters.
- `struct mlx4_en_flow_stats_rx` and `struct mlx4_en_flow_stats_tx`: pause frame, pause duration, and pause transition counters.
- `struct mlx4_en_stat_out_flow_control_mbox`: firmware mailbox layout for flow-control statistics, using big-endian 64-bit fields.
- Count/index macros: `NUM_PKT_STATS`, `NUM_PF_STATS`, `NUM_PORT_STATS`, `NUM_XDP_STATS`, `NUM_PHY_STATS`, `NUM_MAIN_STATS`, `NUM_FLOW_STATS_RX`, `NUM_FLOW_STATS_TX`, `NUM_FLOW_PRIORITY_STATS_RX`, `NUM_FLOW_PRIORITY_STATS_TX`, `NUM_FLOW_STATS`, `FLOW_PRIORITY_STATS_IDX_RX_FRAMES`, `FLOW_PRIORITY_STATS_IDX_TX_FRAMES`, and `NUM_ALL_STATS`.
- Other constants: `NUM_PRIORITIES`, `MLX4_NUM_PRIORITIES`, `NUM_PRIORITY_STATS`, `MLX4_DUMP_ETH_STATS_FLOW_CONTROL`, and `MLX4_FIND_NETDEV_STAT()`.

## Control Flow

This header has no executable control flow. Its structures are embedded in `struct mlx4_en_priv` and filled by Ethernet stats paths. Hardware flow-control stats are read into `struct mlx4_en_stat_out_flow_control_mbox`, converted from big-endian fields, and folded into the Rx/Tx flow stat structures.

The count macros establish the linear order used by stats bitmaps and ethtool output. Main netdev stats come first, followed by port, PF, packet, flow, XDP, and PHY stats as calculated by `NUM_ALL_STATS` and related index macros.

## Dependencies

The file assumes Linux kernel definitions for `u64`, `__be64`, `offsetof`, and `struct net_device_stats` from the including context. It is directly included by `mlx4_en.h`, which provides the broader netdevice and mlx4 Ethernet context.

Within this subset, `mlx4_en.h` embeds each stats structure in `struct mlx4_en_priv` and defines `struct mlx4_en_stats_bitmap` sized by `NUM_ALL_STATS`.

## Integration Points

- Ethernet private state: packet, PF, flow, port, XDP, and PHY stats are fields of `struct mlx4_en_priv`.
- EtHTool stats: numeric count macros and flow-priority index macros are used to map stat names and values into userspace-visible arrays.
- Firmware mailbox stats: `MLX4_DUMP_ETH_STATS_FLOW_CONTROL` selects flow-control dump data, and `struct mlx4_en_stat_out_flow_control_mbox` models the returned payload.
- Netdevice stats: `MLX4_FIND_NETDEV_STAT()` maps a `struct net_device_stats` member to an index in the main netdev stat block.

## Risks

- The hard-coded count macros must match the number of fields emitted by stats string/value code. If a struct gains or loses a counter without updating the macro, ethtool stat indexing can shift.
- There are two priority constants: `NUM_PRIORITIES` is 9 for packet priority arrays, while `MLX4_NUM_PRIORITIES` is 8 for flow-control priority stats. Mixing them would mis-size arrays or indexes.
- The mailbox structure is firmware ABI-facing and big-endian. Incorrect conversion or layout changes can report wrong pause statistics.
- `NUM_MAIN_STATS` is an external contract with netdev stat presentation, not derived from a local struct in this file.

## Test/Build Signals

- Build should confirm that `struct mlx4_en_stats_bitmap` in `mlx4_en.h` compiles with `NUM_ALL_STATS` and that all stats users agree on array lengths.
- EtHTool stats tests should compare the number of stat names with `NUM_ALL_STATS` and verify that flow-priority indexes point to the expected Rx and Tx frame counters.
- Runtime stats validation should exercise normal Tx/Rx traffic, multicast/broadcast traffic, XDP actions, checksum offload, Tx timeout/queue stop events, PHY counters, and pause/PFC traffic.
- Firmware stats tests should verify endian conversion from `mlx4_en_stat_out_flow_control_mbox` and behavior when flow-control dump support is absent.
