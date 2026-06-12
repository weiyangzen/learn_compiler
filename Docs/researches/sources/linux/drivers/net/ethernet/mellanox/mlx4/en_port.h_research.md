# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_port.h

## Purpose
`en_port.h` defines firmware-facing constants and mailbox layouts used by the mlx4 Ethernet port code. It is primarily a shared schema for VLAN filters, multicast commands, link-mode reporting, query-port results, and the large Ethernet statistics dump layout.

## Important APIs/data structures
The header defines `SET_PORT_PROMISC_SHIFT`, `SET_PORT_MC_PROMISC_SHIFT`, `MLX4_EN_NUM_TC`, `VLAN_FLTR_SIZE`, `MLX4_PROT_MASK()`, speed codes, and query-port masks. Important types are `struct mlx4_set_vlan_fltr_mbox`, `enum mlx4_link_mode`, `struct mlx4_en_query_port_context`, and `struct mlx4_en_stat_out_mbox`. The stats mailbox contains big-endian RX/TX counters for size buckets, broadcast/multicast/unicast totals, per-priority and non-VLAN counters, octets, VLAN frames, control frames, length/FCS/PCS errors, drops, and loopback TX counters.

## Control flow
This header has no executable control flow. Its definitions control how `en_port.c` builds mailboxes, decodes query-port results, and indexes hardware statistics. The ordering of fields in `struct mlx4_en_stat_out_mbox` is itself a control contract because `en_stats_adder()` in `en_port.c` relies on constant offsets between priority-specific counters.

## Dependencies
The header uses Linux fixed-width and endian types such as `u8`, `u16`, `__be32`, and `__be64`. It is included by `en_port.c`, `en_netdev.c`, and `en_ethtool.c`, which map firmware link modes to ethtool link modes and hardware stats to driver stats.

## Integration points
`enum mlx4_link_mode` feeds the PTYS-to-ethtool table in `en_ethtool.c`. `struct mlx4_set_vlan_fltr_mbox` is written by `mlx4_SET_VLAN_FLTR()`. `struct mlx4_en_query_port_context` is decoded by `mlx4_en_QUERY_PORT()`. `struct mlx4_en_stat_out_mbox` is consumed by `mlx4_en_DUMP_ETH_STATS()` and indirectly drives ethtool and netdev stats.

## Risks
Any field reordering, type-size change, or endian mismatch can corrupt firmware command interpretation or statistics reporting. The speed constants and link-mode enum values must remain aligned with mlx4 firmware protocol definitions and ethtool mapping logic. Because the stats struct is very large and sparsely documented by comments, adding counters requires checking all consumers and bitmap/string ordering.

## Test/build signals
Build signals are mostly structural: users must compile after any layout change and catch missing field references in `en_port.c` or `en_ethtool.c`. Runtime signals include sane link-mode reporting, correct VLAN filtering, and non-garbled stats in `ethtool -S`, especially per-priority and packet-size bucket counters.
