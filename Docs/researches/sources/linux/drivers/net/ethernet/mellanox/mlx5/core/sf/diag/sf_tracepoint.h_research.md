# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/sf_tracepoint.h

## Purpose
This header defines tracepoints for SF devlink and hardware-controller lifecycle events.

## Important APIs/Data Structures
Trace events include `mlx5_sf_add`, `mlx5_sf_free`, `mlx5_sf_hwc_alloc`, `mlx5_sf_hwc_free`, `mlx5_sf_hwc_deferred_free`, `mlx5_sf_activate`, `mlx5_sf_deactivate`, and `mlx5_sf_update_state`. Payloads include device name, port index, controller, hardware function ID, user SF number, and VHCA state depending on event.

## Control Flow
Tracepoint macros generate declarations or definitions depending on `CREATE_TRACE_POINTS`. The shared event class `mlx5_sf_state_template` avoids repeated field definitions for activate/deactivate events.

## Dependencies
It depends on Linux tracepoint infrastructure, mlx5 driver types, and `sf/vhca_event.h`. Generated trace code depends on the `TRACE_INCLUDE_PATH` value `sf/diag`.

## Integration Points
`sf/devlink.c` defines these tracepoints and calls them during devlink SF add/free/activate/deactivate/update. `sf/hw_table.c` uses the hardware-controller allocation/free/deferred-free tracepoints.

## Risks
Tracepoint fields are consumed by diagnostics. Changing names, types, or print formats can break observability. Callers must pass function IDs and controller values consistently so traces can correlate devlink and hardware-table state.

## Test/Build Signals
Build validates trace generation. Runtime validation is via ftrace/perf while creating, activating, deleting, and deferred-freeing SFs.
