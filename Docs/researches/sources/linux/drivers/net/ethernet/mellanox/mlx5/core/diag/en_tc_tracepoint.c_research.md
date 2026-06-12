# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.c

## Purpose
Provides helper implementations and tracepoint definitions for mlx5e TC flower action tracing.

## Important APIs/Data Structures
- `put_ids_to_array()` copies `flow_action_entry` IDs into a bounded integer array.
- `parse_action()` converts action IDs to readable action names using `FLOWACT2STR`.
- `CREATE_TRACE_POINTS` emits tracepoint storage for `en_tc_tracepoint.h`.

## Control Flow
Flower tracepoints call `put_ids_to_array()` while assigning trace entries. Print formatting calls `parse_action()`, which iterates action IDs, appends known names to `trace_seq`, and falls back to numeric output for unknown IDs.

## Dependencies
Depends on `en_tc_tracepoint.h`, `net/flow_offload.h`, and the kernel trace sequence API.

## Integration Points
Used by TC offload paths that trace flower configure/delete/stats/neigh updates.

## Risks
The fixed action-name table must stay aligned with `enum flow_action_id`; unknown or future IDs are printed numerically. Action arrays are bounded by the caller-provided count, so mismatched sizes would truncate diagnostics.

## Test/Build Signals
Compile validates tracepoint generation and enum references. Runtime signals are readable `mlx5e_configure_flower`, `mlx5e_delete_flower`, and related trace events with decoded actions.
