# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.c

## Purpose
`qos.c` implements mlx5 E-Switch QoS scheduling hierarchy management. It backs legacy vport rate controls and devlink rate APIs with firmware scheduling elements for root TSARs, vports, rate nodes, rate limiters, TC arbiters, vport TC nodes, maximum rates, minimum-rate shares, and traffic-class bandwidth shares.

## Important APIs/Data Structures
- `struct mlx5_qos_domain` serializes QoS changes and stores top-level scheduling nodes.
- `struct mlx5_esw_sched_node` represents a scheduling element or logical rate object with firmware index, max/min rates, computed bandwidth share, parent/children links, type, E-Switch, vport, level, TC, and TC bandwidth array.
- `mlx5_esw_qos_init()` and `_cleanup()` allocate/release the domain.
- `mlx5_esw_qos_set_vport_rate()` and `_get_vport_rate()` provide vport rate APIs.
- Devlink rate APIs set leaf/node tx share, tx max, TC bandwidth, create/delete nodes, and set parents.
- `mlx5_esw_qos_vport_update_parent()` attaches/detaches vport leaves to devlink rate nodes.
- `mlx5_esw_qos_vport_qos_free()`, `mlx5_esw_qos_vport_disable()`, and trace helper getters manage vport QoS lifetime.

## Control Flow
QoS operations take the domain mutex. The first active QoS object creates a root E-Switch TSAR and increments a refcount; the last object destroys it. Vport max/min-rate setters lazily create a vport scheduling node when needed, configure firmware max average bandwidth, and normalize minimum rates into firmware `bw_share` values among siblings. Devlink node creation creates a vports TSAR under the root. Parent updates may destroy and recreate scheduling elements under a new parent, with validation for same E-Switch ownership, empty nodes, unsupported TC-arbiter parents, and maximum hierarchy depth.

TC bandwidth control can transform a vport or node between normal vport/vports TSAR scheduling and TC arbitration. Leaf TC bandwidth uses a vport-level TC arbiter or rate limiter depending on parent type, creates per-TC vport scheduling elements, and applies per-TC bandwidth shares. Node TC bandwidth converts a vports node into a TC arbiter node with per-TC child TSARs, moves existing vports into those TC paths, and can restore the old vports TSAR form when disabled.

## Dependencies
- Includes `eswitch.h`, `lib/mlx5.h`, `esw/qos.h`, `en/port.h`, and QoS tracepoints.
- Uses firmware scheduling commands: create, modify, and destroy scheduling element.
- Uses capability checks for QoS, E-Switch scheduling, element types, TSAR types, bandwidth share support, max scheduling depth, max traffic classes, and link speed.
- Devlink rate APIs supply extack messages and rate values in bytes/sec that are converted to Mbps.

## Integration Points
- `legacy.c` delegates vport rate setting to `mlx5_esw_qos_set_vport_rate()`.
- `devlink_port.c` creates/destroys devlink rate leaves and clears QoS parents during unregister.
- Devlink rate callbacks call the leaf/node setters in this file.
- Tracepoint definitions in `diag/qos_tracepoint.h` record QoS lifecycle and configuration.
- Link speed checks use uplink netdev/LAG state or port maximum link speed.

## Risks
- Scheduling hierarchy mutations are complex and can temporarily destroy firmware objects before recreating replacements; restore paths log but cannot always fully recover.
- Minimum-rate normalization ignores nodes from other E-Switches and root TSAR, so parent ownership and node lists must stay correct.
- TC arbitration cannot switch directly between vport-level and node-level modes; callers receive `-EOPNOTSUPP`.
- Node parent updates have a likely fragile restore path when `curr_parent` is `NULL` in the error case for vports-node update.
- Rate conversion rejects non-1Mbps units and rates above link speed; LAG speed discovery may require RTNL.
- Empty QoS objects are pruned only after devlink operations call `esw_vport_qos_prune_empty()`.

## Test/Build Signals
- Build with mlx5 E-Switch QoS and devlink rate support.
- Test legacy max/min vport rates and devlink `rate leaf` tx_share/tx_max.
- Test devlink rate node create/delete, parent assignment, vport parent assignment, and invalid cross-E-Switch parent assignment.
- Test TC bandwidth on leaves and nodes, including disable paths, unsupported TC indexes, and maximum depth failures.
- Tracepoints `mlx5_esw_vport_qos_*` and `mlx5_esw_node_qos_*` plus firmware scheduling command warnings are key diagnostics.
