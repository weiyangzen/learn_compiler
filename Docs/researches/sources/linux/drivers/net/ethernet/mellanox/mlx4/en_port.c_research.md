# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_port.c

## Purpose
`en_port.c` contains port-level mailbox command helpers and statistics folding for mlx4 Ethernet ports. It programs the VLAN filter, queries link state/speed/autoneg/transceiver information, folds software ring counters into netdev stats, and dumps hardware Ethernet statistics into the driver's structured stats caches.

## Important APIs/data structures
The file exports `mlx4_SET_VLAN_FLTR()`, `mlx4_en_QUERY_PORT()`, `mlx4_en_fold_software_stats()`, and `mlx4_en_DUMP_ETH_STATS()`. It consumes `struct mlx4_set_vlan_fltr_mbox`, `struct mlx4_en_query_port_context`, and `struct mlx4_en_stat_out_mbox` from `en_port.h`, plus `struct mlx4_counter`, `struct mlx4_en_priv`, `struct mlx4_en_dev`, and the per-ring TX/RX counter fields. The local `en_stats_adder()` helper sums per-priority counter blocks using fixed offsets in the firmware mailbox layout.

## Control flow
`mlx4_SET_VLAN_FLTR()` allocates a command mailbox, converts `priv->active_vlans` into the hardware bitmap layout in reverse entry order, issues `MLX4_CMD_SET_VLAN_FLTR`, and frees the mailbox. `mlx4_en_QUERY_PORT()` issues `MLX4_CMD_QUERY_PORT`, decodes link state, speed, autoneg, and transceiver fields into `priv->port_state`, then frees the mailbox. `mlx4_en_DUMP_ETH_STATS()` allocates normal and priority-flow-control mailboxes, dumps hardware stats, optionally fetches flow-control stats, locks `stats_lock`, folds software ring counters, resets and aggregates driver counters, copies hardware packet/byte/error/PFC counters into `dev->stats` and private stats structures, then releases the lock and mailboxes.

## Dependencies
The file depends on mlx4 command mailboxes, `mlx4_cmd()`, `mlx4_cmd_box()`, core counter APIs, VLAN constants, and the port mailbox structures in `en_port.h`. It reads RX counters populated by `en_rx.c` and TX counters populated by the TX path, and it updates stats consumed by `en_ethtool.c`, `en_netdev.c`, and Linux `ndo_get_stats64`.

## Integration points
VLAN callbacks in `en_netdev.c` call `mlx4_SET_VLAN_FLTR()`. Link-state work, ethtool link settings, and self-tests call `mlx4_en_QUERY_PORT()`. The delayed stats work in `en_netdev.c` calls `mlx4_en_DUMP_ETH_STATS()`, and ethtool stats reporting reads the caches it populates. `mlx4_en_fold_software_stats()` is also used directly by netdev stats paths.

## Risks
Mailbox structure layouts must match firmware exactly, including endian conversions and priority counter ordering. Stats folding uses `READ_ONCE()` on live ring counters but still depends on `stats_lock` for coherent aggregate updates. Slave, master, and normal PF modes expose different hardware stats, so changes must preserve the existing conditional behavior. The VLAN bitmap construction depends on `VLAN_FLTR_SIZE * 32` matching the VLAN ID space.

## Test/build signals
Build signals include command mailbox type compatibility and field names in the stats mailbox structures. Runtime signals include VLAN filtering changes, accurate `ip -s link` and `ethtool -S` counters, link speed reporting for 100M through 56G values, PFC stats only when flow stats are supported, and successful reset-mode stats dump when clearing counters.
