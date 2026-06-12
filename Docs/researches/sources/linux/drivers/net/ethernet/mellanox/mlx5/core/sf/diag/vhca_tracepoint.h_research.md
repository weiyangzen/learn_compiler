# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/vhca_tracepoint.h

## Purpose
This header defines the VHCA state-change tracepoint used by SF event handling.

## Important APIs/Data Structures
It defines `TRACE_EVENT(mlx5_sf_vhca_event)` with payload fields for device name, hardware function ID, software SF number, and new VHCA state. The event consumes `struct mlx5_vhca_state_event`.

## Control Flow
There is no normal runtime control flow beyond tracepoint macro expansion. The event is emitted after VHCA state is queried and before the blocking notifier chain is called.

## Dependencies
It depends on Linux tracepoints, mlx5 driver types, and `sf/vhca_event.h`. `TRACE_INCLUDE_PATH` must remain `sf/diag`.

## Integration Points
`sf/vhca_event.c` includes this file with `CREATE_TRACE_POINTS` and calls `trace_mlx5_sf_vhca_event()` for every handled VHCA state update.

## Risks
Trace payload must match the lifetime of the event object passed by the caller. Diagnostic tools may rely on field names and units, so changes are compatibility-sensitive.

## Test/Build Signals
Build validates generated trace code. Runtime validation is observing VHCA allocated/active/in-use/teardown events in trace output.
