# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.c

## Purpose
Builds the port-selection flow steering pipeline for mlx5 LAG. It creates TTC classifier tables and per-traffic-type match definers so packets hash into buckets whose rules forward to selected uplink VHCA IDs.

## Important APIs/Data Structures
Public APIs are `mlx5_lag_port_sel_create()`, `mlx5_lag_port_sel_modify()`, and `mlx5_lag_port_sel_destroy()`. Internal helpers create `struct mlx5_lag_definer` objects: match definer, flow table, hash-split flow group, and one rule per `port * bucket`. `struct mlx5_lag_port_sel` stores the traffic-type bitmap, tunnel flag, and inner/outer TTC/definer sets.

## Control Flow
Create first maps the requested `netdev_lag_hash` to traffic types and tunnel awareness. It then creates outer definers for each selected traffic type and inner definers when tunnel hashing is needed. Optional inner TTC is created before the outer TTC; the outer TTC can route tunnel traffic to the inner TTC. Each definer table is populated with rules whose destinations are uplinks identified by VHCA ID from the supplied 1-based `ports[]` map. Modify walks existing definer rules and updates only destinations whose `ldev->v2p_map` differs from the new map. Destroy tears down outer TTC, optional inner TTC, all rules/groups/tables/definers, then clears state.

## Dependencies
Depends on mlx5 flow namespace `MLX5_FLOW_NAMESPACE_PORT_SEL`, flow table/group/rule APIs, match definer APIs, TTC helpers from `lib/fs_ttc.h`, LAG device iteration and PF lookup helpers, and firmware fields for port-selection definer formats.

## Integration Points
Used by LAG activation paths that need hardware bucket-to-port selection. It integrates with TTC classification to direct IPv4/IPv6/TCP/UDP/any traffic to traffic-specific hash definer tables. Destination updates let LAG rebalance bucket ownership without rebuilding the full table graph.

## Risks
The code relies on exact firmware definer format IDs and masks for outer and inner headers. `ports[]` is 1-indexed while helper lookups are 0-indexed, so off-by-one errors would select the wrong VHCA. Error unwind during nested rule creation is complex and must delete all earlier rules. Modify is not transactional across all traffic types: an error after some destination changes can leave partial updates.

## Test/Build Signals
Requires `CONFIG_MLX5_ESWITCH`, port-selection namespace support, and relevant definer capabilities. Test signals include successful table creation for all hash modes (`L34`, `E34`, `L23`, `E23`, fallback any), tunnel and non-tunnel setups, bucket remap modifications, and cleanup after create failures.
