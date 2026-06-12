# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.h

## Purpose
Declares mlx5 flow-steering tracepoints for flow table, flow group, FTE, and rule lifecycle events.

## Important APIs/Data Structures
- Trace events include `mlx5_fs_add_ft`, `mlx5_fs_del_ft`, `mlx5_fs_add_fg`, `mlx5_fs_del_fg`, `mlx5_fs_set_fte`, `mlx5_fs_del_fte`, `mlx5_fs_add_rule`, and `mlx5_fs_del_rule`.
- `ACTION_FLAGS` maps flow-context action bits into trace output.
- `parse_fs_hdrs()` and `parse_fs_dst()` are helper callbacks implemented in `fs_tracepoint.c`.

## Control Flow
Flow-steering code emits events as objects are created, modified, or destroyed. Event assignment copies IDs, levels, priorities, masks, values, action flags, and destination info; print functions format details through helper parsers.

## Dependencies
Depends on tracepoint infrastructure, trace sequences, and `../fs_core.h`.

## Integration Points
Used by mlx5 flow-steering core and Ethernet steering layers to debug rule programming.

## Risks
Tracepoint payloads expose internal IDs and firmware match layout; consumers may break if internal flow-steering structures change. Large match buffers increase trace overhead when events are enabled.

## Test/Build Signals
Build with tracing should generate mlx5 fs events. Runtime validation is ftrace/perf output during flow table/group/rule programming.
