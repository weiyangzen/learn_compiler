# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.h

## Purpose
Declares mlx5e TC flower tracepoints for configure, delete, stats, and neighbor-used updates.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(mlx5e_flower_template)` shares fields for configure/delete flower events.
- `TRACE_EVENT(mlx5e_stats_flower)` records cookie, packet count, byte count, and last-used time.
- `TRACE_EVENT(mlx5e_tc_update_neigh_used_value)` records neighbor key and used-state updates.
- Helper prototypes `put_ids_to_array()` and `parse_action()` are implemented in the matching `.c`.

## Control Flow
TC code emits tracepoints with flow attributes and actions. The template copies cookie, protocol, priority, chain, destination attribute, and action IDs, then print logic decodes actions through `parse_action()`.

## Dependencies
Depends on Linux tracepoint support, `net/flow_offload.h`, `en_rep.h`, and the implementation file that creates tracepoints.

## Integration Points
Integrated with mlx5e TC offload and representor neighbor code for runtime observability.

## Risks
Trace fields mirror TC data structures; kernel API drift can break builds or produce stale diagnostics. The tracepoint includes net device names and neighbor data, so consumers should treat output as diagnostic state, not ABI.

## Test/Build Signals
Build with tracing and TC offload support. Runtime signals are visible mlx5 trace events while adding/deleting flower filters or updating neighbor usage.
