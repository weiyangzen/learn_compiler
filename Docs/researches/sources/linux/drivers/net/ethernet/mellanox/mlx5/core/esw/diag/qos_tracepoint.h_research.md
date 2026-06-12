# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/qos_tracepoint.h

## Purpose
`qos_tracepoint.h` defines mlx5 E-Switch QoS trace events for vport and scheduling-node creation, configuration, and destruction.

## Important APIs/Data Structures
- `TRACE_EVENT(mlx5_esw_vport_qos_destroy)` records device name, vport ID, and scheduling element index.
- `mlx5_esw_vport_qos_template` backs vport create/config events with vport ID, scheduling element index, bandwidth share, max rate, and parent pointer.
- `mlx5_esw_node_qos_template` backs node create/destroy events with node pointer and TSAR index.
- `TRACE_EVENT(mlx5_esw_node_qos_config)` records node pointer, TSAR index, bandwidth share, and max rate.

## Control Flow
The header uses Linux tracepoint macros to declare event layouts and concrete events. It configures `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` after the include guard for trace generation.

## Dependencies
- Includes `<linux/tracepoint.h>`, `eswitch.h`, and `qos.h`.
- Calls QoS helpers `mlx5_esw_qos_vport_get_sched_elem_ix()` and `mlx5_esw_qos_vport_get_parent()`.
- `qos.c` defines `CREATE_TRACE_POINTS` before including this header.

## Integration Points
- `qos.c` emits vport create/config/destroy and node create/config/destroy events around firmware scheduling element operations.
- Tracing users can observe devlink rate operations and legacy vport rate changes.

## Risks
- Tracepoint format is visible to tooling; changing field names or meaning can break consumers.
- Parent pointers are diagnostic only and may not be stable beyond the event.
- Events rely on vport QoS state still being valid when emitted.

## Test/Build Signals
- Build must generate trace definitions once without duplicate trace system definitions.
- Runtime validation can enable `mlx5:mlx5_esw_*qos*` events and exercise devlink rate and vport rate operations.
