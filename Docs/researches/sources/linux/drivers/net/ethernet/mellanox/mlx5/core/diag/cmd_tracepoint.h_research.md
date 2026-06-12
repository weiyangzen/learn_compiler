# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/cmd_tracepoint.h

## Purpose
Defines the `mlx5_cmd` tracepoint used to record mlx5 command failures with opcode, op_mod, status, syndrome, and errno.

## Important APIs/Data Structures
- `TRACE_EVENT(mlx5_cmd)` captures string names and numeric command status fields.
- `TRACE_SYSTEM mlx5`, `TRACE_INCLUDE_PATH`, and `TRACE_INCLUDE_FILE` integrate with Linux tracepoint generation.

## Control Flow
There is no conventional function flow. Including this header with `CREATE_TRACE_POINTS` emits tracepoint definitions; other includes see declarations. At runtime, callers emit `trace_mlx5_cmd(...)` and the tracepoint formats the payload through `TP_printk`.

## Dependencies
Depends on Linux tracepoint and trace sequence headers and kernel trace build conventions.

## Integration Points
Command execution code can include this header to instrument command failures under the shared mlx5 trace system.

## Risks
Changing field order or types breaks trace consumers. The print format says "failed", so using the tracepoint for non-failure events would mislead diagnostics.

## Test/Build Signals
Build with tracing enabled should generate `trace_mlx5_cmd`. Runtime signals are entries under ftrace/perf for mlx5 command failures with expected fields.
